The reason your Parse Server can connect to PostgreSQL without any `ports:` configuration in the PostgreSQL Docker Compose service is that Docker provides an internal network where containers can communicate directly.

The important distinction is between container-to-container communication and communication from outside Docker.

## 1. How your current setup works

Your architecture probably looks something like this:

Your Raspberry Pi (Docker host)

192.168.1.119

Published port 1337

Docker network

Internal container communication

Parse Server

Service: `parse`

Port: 1337

PostgreSQL

Service: `db`

Port: 5432

db:5432 — internal connection

Illustrative setup, assuming both services share a Docker network.

Docker Compose normally creates a network automatically for services defined in the same Compose project.

For example, suppose your `compose.yml` contains:

```
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_DB: notiz
      POSTGRES_USER: notiz_parse
      POSTGRES_PASSWORD: example_password

  parse:
    build: .
    ports:
      - "127.0.0.1:1337:1337"
      - "192.168.1.119:1337:1337"
    depends_on:
      - db
```

Notice that the PostgreSQL service has no `ports:` section.

Nevertheless, the Parse Server container can connect to PostgreSQL using:

```
db:5432
```

This works because:

- `db` is the Docker Compose service name.
- `5432` is PostgreSQL's default listening port.
- Docker's internal DNS resolves `db` to the database container's internal IP address.

## 2. Where does server.js get the database connection?

Inside your `server.js`, you probably have something similar to:

```
const server = new ParseServer({
  databaseURI:
    "postgres://notiz_parse:password@db:5432/notiz",
  appId: "myAppId",
  masterKey: "myMasterKey",
  serverURL: "http://localhost:1337/parse"
});
```

The important part is:

```
postgres://notiz_parse:password@db:5432/notiz
```

Let's break it down:

| Component     | Meaning                                 |
| ------------- | --------------------------------------- |
| `postgres://` | PostgreSQL connection protocol          |
| `notiz_parse` | PostgreSQL username                     |
| `password`    | User's database password                |
| `db`          | Database hostname (Docker service name) |
| `5432`        | PostgreSQL port                         |
| `notiz`       | Database name                           |

Your actual `server.js` might instead read the database URI from an environment variable:

```
databaseURI: process.env.DATABASE_URI
```

In that case, the connection string is supplied through Docker Compose or an environment file rather than being written directly in `server.js`.

## 3. What exactly does `ports:` do?

You mentioned:

```
ports:
  - "127.0.0.1:1337:1337"
  - "192.168.1.119:1337:1337"
```

The general format is:

```
HOST_IP:HOST_PORT:CONTAINER_PORT
```

Your configuration means:

| Configuration             | Meaning                                                        |
| ------------------------- | -------------------------------------------------------------- |
| `127.0.0.1:1337:1337`     | Allow connections to Parse Server from the Raspberry Pi itself |
| `192.168.1.119:1337:1337` | Allow connections through the Raspberry Pi's LAN IP            |

For example, your Android application on the same local network could access Parse Server using:

```
http://192.168.1.119:1337/parse
```

However, PostgreSQL does not need a published port, because Parse Server connects to it through Docker's internal network.

This also provides a security benefit: other computers on your LAN cannot directly access PostgreSQL through a published host port.

## 4. How can you verify this yourself?

On your Raspberry Pi, run:

```
sudo docker compose ps
```

This displays your running containers and their published ports.

Next, inspect the Docker networks:

```
sudo docker network ls
```

You might see:

```
NETWORK ID     NAME             DRIVER
abc123         notiz_default    bridge
```

Inspect that network:

```
sudo docker network inspect notiz_default
```

Look at the `Containers` section. If both PostgreSQL and Parse Server appear there, they share that Docker network.

You can also test the connection directly from the Parse Server container:

```
sudo docker compose exec parse \
  getent hosts db
```

If `getent` is installed, this should return an internal IP address for the `db` service.

One important qualification: if your PostgreSQL and Parse Server are defined in two separate Compose projects, they do not automatically share a network. They must be attached to a common network, or another connection method must be configured.

The key concept: The `ports:` section is for publishing container ports on the Docker host. It is not required for communication between containers sharing a Docker network.

A PostgreSQL connection URL follows a similar structure to an HTTP URL or SSH connection.

Consider:

```
postgres://notiz_parse:password@db:5432/notiz
```

Here is the breakdown:

| Component     | Meaning                         | Example                                   |
| ------------- | ------------------------------- | ----------------------------------------- |
| `postgres://` | Connection scheme/protocol      | Like `http://`                            |
| `notiz_parse` | Username                        | Like an SSH username                      |
| `password`    | Password for authentication     | PostgreSQL user password                  |
| `@`           | Separates credentials from host | Similar to `user@host` in SSH             |
| `db`          | Hostname                        | Docker service name instead of IP address |
| `5432`        | Network port                    | Like SSH's default port `22`              |
| `/notiz`      | Database name                   | Which database to connect to              |

### Comparison with SSH

SSH connection:

```
ssh -p 22 user@192.168.1.119
```

PostgreSQL connection:

```
postgres://notiz_parse:password@db:5432/notiz
```

Both specify a username, destination host, and port. PostgreSQL additionally specifies the database name and normally includes a password in the connection URI.

### Why does `db` work instead of an IP address?

Docker provides an internal DNS service.

For example, suppose your PostgreSQL container has the internal IP address `172.18.0.2`.

When Parse Server connects to:

```
db:5432
```

Docker resolves `db` to that container's IP address.

Parse Server

Connects to db:5432

Docker DNS

`db` → `172.18.0.2` (example)

PostgreSQL Container

172.18.0.2:5432

One important difference: `postgres://` is not HTTP. It identifies a PostgreSQL connection, which uses PostgreSQL's own database communication protocol over TCP.

Also remember: The hostname `db` works only when the connecting container can resolve that name on a shared Docker network. It generally will not work directly from your Mac or another computer on your LAN.