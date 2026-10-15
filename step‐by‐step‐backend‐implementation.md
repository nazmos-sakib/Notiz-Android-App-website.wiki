## Confirm your hardware and network
```bash
uname -m
cat /etc/os-release
ip a
```

## persistent SSD storage

configure SSD to mount automatically whenever the Pi starts, then verify that it works after a reboot.

**Run these commands on your Raspberry Pi through SSH.** This tutorial assumes Raspberry Pi OS or Ubuntu.

### 1. Identify the SSD

Run:

```bash
lsblk -o NAME,SIZE,MODEL,FSTYPE,UUID,MOUNTPOINTS
```

Example output:

```text
NAME        SIZE MODEL       FSTYPE UUID        MOUNTPOINTS
sda       465.8G External SSD
└─sda1    465.8G             ext4   abcd-1234
mmcblk0    59.5G
├─mmcblk0p1                  vfat               /boot/firmware
└─mmcblk0p2                  ext4               /
```

In this example:

- `sda` is the SSD.
- `sda1` is its partition.
- `mmcblk0` is the SD card containing the operating system.

If the SSD already contains `/`, the Pi is already running from it. Skip the mounting steps below; create the data directories in step 6 directly.

### 2. Check the SSD’s filesystem

Look at the `FSTYPE` column.

- **`ext4`:** continue below.

### 3. Create a permanent mount point

We’ll use `/srv/notiz` as the location for backend storage.

```bash
sudo mkdir -p /srv/notiz
```

Check that this directory is empty:

```bash
sudo ls -la /srv/notiz
```

Only `.` and `..` should appear. If other files appear, stop before mounting over them.

If `lsblk` shows that the SSD is already mounted elsewhere, check whether it already has a permanent configuration:

```bash
cat /etc/fstab
```

Do not add a second mount entry for the same partition. If you already have one, use that mount location instead of `/srv/notiz` throughout this tutorial.

### 4. Configure automatic mounting

First, get the partition UUID. Replace `/dev/sda1` with your verified SSD partition:

```bash
sudo blkid /dev/sda1
```

Example:

```text
/dev/sda1: UUID="abcd-1234" TYPE="ext4"
```

The UUID identifies the filesystem even if Linux changes the device name.

Back up the mount configuration:

```bash
sudo cp -a /etc/fstab /etc/fstab.backup-before-notiz
```

Open it:

```bash
sudo nano /etc/fstab
```

Add this line at the bottom, replacing `YOUR-SSD-UUID` with the actual UUID, without quotation marks:

```text
UUID=YOUR-SSD-UUID /srv/notiz ext4 defaults,noatime,nofail,x-systemd.device-timeout=10s 0 2
```

These options mean:

- Mount the SSD at `/srv/notiz`.
- Reduce unnecessary access-time writes.
- Allow the Pi to boot if the SSD is disconnected.
- Wait up to 10 seconds for the device.

Save with **Ctrl+O**, press **Enter**, then exit with **Ctrl+X**.

> Because the Pi can boot without the SSD, we’ll later configure the backend to require this mount before starting. This prevents database files from accidentally being written to the SD card.

### 5. Test the mount before rebooting

Reload the configuration and mount the SSD:

```bash
sudo systemctl daemon-reload
sudo mount /srv/notiz
```

Verify:

```bash
findmnt --mountpoint /srv/notiz
```

```bash
df -h /srv/notiz
```

The output should show your SSD partition, `ext4`, and its expected capacity.

**If mounting fails, fix the error before rebooting.** Reopen `/etc/fstab` and check the UUID and spelling.

Now test writing:

```bash
sudo touch /srv/notiz/.notiz-storage-test
```

### 6. Create persistent backend directories

Only continue after `findmnt` confirms the SSD is mounted:

```bash
sudo mkdir -p /srv/notiz/mongodb
sudo mkdir -p /srv/notiz/files
sudo mkdir -p /srv/notiz/backups
```

Their purposes are:

| Directory | Purpose |
|---|---|
| `/srv/notiz/mongodb` | Database storage if we deploy MongoDB |
| `/srv/notiz/files` | Attachment storage if we use a filesystem adapter |
| `/srv/notiz/backups` | Temporary local backup copies |

Keep these directories owned by root for now. We’ll assign the appropriate service permissions during deployment. **Do not use `chmod 777`.**

Backups on this SSD will not protect against SSD failure; later we’ll also configure copies elsewhere.

### 7. Reboot and verify persistence

Reboot:

```bash
sudo reboot
```

The SSH connection will close. Reconnect after the Pi starts, then run:

```bash
findmnt --mountpoint /srv/notiz
```

```bash
df -h /srv/notiz
```

```bash
sudo ls -l /srv/notiz/.notiz-storage-test
```

Success means:

- The SSD mounted automatically at `/srv/notiz`.
- Its expected capacity is displayed.
- The test file still exists.

### 8. Automatic service restart: the next stage

The SSD is now persistent. Parse and the database will need their own restart configuration once installed:

- Docker starts automatically at boot.
- Backend containers restart after failures.
- Backend startup requires the SSD mount.
- A reboot test confirms the API and database recover.

configure these together during server installation so their startup order is correct.

```bash
findmnt --mountpoint /srv/notiz
df -h /srv/notiz
```

## Docker and Docker Compose:

**install Docker and Docker Compose, enable startup after reboot, and make Docker wait for the SSD**.

Docker officially supports Debian 13 and ARM64. These commands follow its [Debian installation guide](https://docs.docker.com/engine/install/debian/).

One hardware detail changes our database plan: standard MongoDB 5.0+ ARM binaries require ARMv8.2-A, which the Pi 4’s CPU lacks. Before deploying the database, we’ll evaluate Parse’s PostgreSQL support against your app’s backend requirements. Don’t install an old MongoDB version as a workaround. [MongoDB compatibility explanation](https://www.mongodb.com/community/forums/t/core-dump-on-mongodb-5-0-on-rpi-4/115291/14)

Run everything below **on the Pi through SSH**. assuming the SSD is mounted at `/srv/notiz`.

### 1. Check for an existing Docker installation

```bash
docker --version
```

```bash
dpkg -l docker.io docker-compose docker-doc podman-docker containerd runc 2>/dev/null
```

If Docker already works or any listed package has `ii` at the start of its row, send the output before continuing. This avoids replacing an existing installation.

Otherwise, continue.

### 2. Install the repository prerequisites

```bash
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
```

Download Docker’s signing key:

```bash
sudo curl -fsSL https://download.docker.com/linux/debian/gpg \
  -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

### 3. Add Docker’s Debian repository

Copy this whole block:

```bash
sudo tee /etc/apt/sources.list.d/docker.sources > /dev/null <<'EOF'
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: trixie
Components: stable
Architectures: arm64
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

Install Docker and its Compose plugin:

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin
```

### 4. Make Docker depend on the SSD

First, confirm the mount:

```bash
findmnt --mountpoint /srv/notiz
```

It must show the SSD. Then create a systemd configuration override:

```bash
sudo mkdir -p /etc/systemd/system/docker.service.d
```

```bash
sudo tee /etc/systemd/system/docker.service.d/notiz-storage.conf > /dev/null <<'EOF'
[Unit]
RequiresMountsFor=/srv/notiz
ConditionPathIsMountPoint=/srv/notiz
EOF
```

This makes Docker require the storage mount and refuse to start if `/srv/notiz` is merely an ordinary directory.

This applies to **all Docker containers on this Pi**, which is appropriate for a dedicated backend host. It prevents future database containers from writing into the underlying SD-card directory when the SSD is absent.

### 5. Enable automatic startup

```bash
sudo systemctl daemon-reload
sudo systemctl enable containerd.service docker.service
sudo systemctl restart docker.service
```

Check the service:

```bash
sudo systemctl is-enabled docker
sudo systemctl is-active docker
```

Expected results:

```text
enabled
active
```

Docker’s service starts at boot. Later, each backend container will also receive a restart policy so Parse and the database restart automatically.

### 6. Verify Docker and Compose

```bash
sudo docker run --rm hello-world
```

Look for:

```text
Hello from Docker!
```

Then:

```bash
sudo docker compose version
```

It should print a version number.

Use `sudo docker` throughout this setup; there is no need to change your user’s group membership.

### 7. Verify startup after a reboot

```bash
sudo reboot
```

Reconnect through SSH, then run:

```bash
findmnt --mountpoint /srv/notiz
sudo systemctl is-enabled docker
sudo systemctl is-active docker
sudo docker info --format 'Architecture={{.Architecture}}'
sudo docker compose version
free -h
```

The SSD should be mounted, and Docker should report `enabled` and `active`.

If Docker fails to start, collect its diagnostic output:

```bash
sudo journalctl -u docker -b --no-pager -n 60
```

## Deploy PostgreSQL database in docker

Ater Docker is working, **create a persistent PostgreSQL database on the SSD and verify that it restarts after reboot**.

For Pi 4, use PostgreSQL as the development backend database. Parse supports PostgreSQL, but we still need to test your Cloud Code, indexes, and synchronization before migrating existing users. Its compatibility table includes PostgreSQL 17 with PostGIS 3.5. [Parse compatibility documentation](https://github.com/parse-community/parse-server#postgresql)

Run these commands **on the Pi**.

### 1. Select your actual SSD mount point

This command asks you to enter the path, so we won’t assume its location:

```bash
read -r -p "Enter your SSD mount point: " NOTIZ_SSD
```

For example, enter `/mnt/ssd` **only if that is your actual mount point**.

Verify it:

```bash
findmnt --mountpoint "$NOTIZ_SSD"
```

**Continue only if this displays your SSD.** Keep this SSH session open so the variable remains available.

### 2. Create the deployment directory

```bash
sudo mkdir -p "$NOTIZ_SSD/notiz-backend"
sudo chown "$(id -u):$(id -g)" "$NOTIZ_SSD/notiz-backend"
cd "$NOTIZ_SSD/notiz-backend"
```

Create its subdirectories:

```bash
mkdir -p database initdb secrets
chmod 700 secrets
sudo mkdir -p postgres-data
```

Everything in this deployment directory will reside on the SSD.

### 3. Generate the database administrator password

```bash
sudo apt install -y openssl
```

one command block.

```bash
(
  umask 077
  openssl rand -hex 32 > secrets/postgres_password
)
```

The block:
- Generates a random password.
- Saves it in secrets/postgres_password.
- Makes the file readable and writable only by your user.
- Uses parentheses to keep the permission setting limited to this command block.
No output is expected when it succeeds. Verify the file exists without displaying the password:

```bash
ls -l secrets/postgres_password
```

The password is saved locally without printing it. **Do not share this file or rerun this password-generation command after initializing the database.**

The official PostgreSQL image supports loading the initial password from a file. [PostgreSQL Docker image documentation](https://hub.docker.com/_/postgres)

### 4. Create the database image configuration

We’ll include PostGIS so the database has the extension used by Parse’s PostgreSQL adapter.

```bash
nano database/Dockerfile
```

Paste:

```dockerfile
FROM postgres:17-bookworm

RUN apt-get update \
    && apt-get install -y --no-install-recommends postgresql-17-postgis-3 \
    && rm -rf /var/lib/apt/lists/*
```

Save with **Ctrl+O**, **Enter**, then **Ctrl+X**.

The base image supports ARM64. We’re selecting PostgreSQL major version 17; before production, we’ll record and pin the tested image versions. [Official image information](https://hub.docker.com/_/postgres)

Create the database initialization script:

```bash
nano initdb/01-extensions.sql
```

Paste:

```sql
CREATE EXTENSION IF NOT EXISTS postgis;
```

Save and exit.

### 5. Create the Docker Compose configuration

```bash
nano compose.yaml
```

Paste exactly:

```yaml
name: notiz

services:
  db:
    build:
      context: ./database
    restart: unless-stopped
    environment:
      POSTGRES_USER: postgres
      POSTGRES_DB: notiz
      POSTGRES_PASSWORD_FILE: /run/secrets/postgres_password
    secrets:
      - postgres_password
    volumes:
      - type: bind
        source: ./postgres-data
        target: /var/lib/postgresql/data
        bind:
          create_host_path: false
      - type: bind
        source: ./initdb
        target: /docker-entrypoint-initdb.d
        read_only: true
        bind:
          create_host_path: false
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d notiz"]
      interval: 10s
      timeout: 5s
      retries: 12
      start_period: 30s
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

secrets:
  postgres_password:
    file: ./secrets/postgres_password
```

This configuration:

- Stores database files in the SSD’s `postgres-data` directory.
- Restarts the database after reboot unless you explicitly stopped it.
- Keeps the database port unpublished.
- Limits container log growth.

The `postgres` account is for administration. We’ll create a separate account for Parse when connecting the server.

### 6. Build and start the database

Check the configuration:

```bash
sudo docker compose config --quiet
```

No output means the configuration passed validation.

Build and start:

```bash
sudo docker compose up -d --build
```

this command created and started the container with that restart policy:
```
Pi boots
→ systemd starts Docker after the SSD mounts
→ Docker reads the existing container’s restart policy
→ Docker starts the db container
→ PostgreSQL starts inside it
```

The first build may take several minutes.

Check its status:

```bash
sudo docker compose ps
```

Wait until the database shows **healthy**. If it does not, inspect:

```bash
sudo docker compose logs --tail=80 db
```



### 7. Verify the database and storage

Run a real database query:

```bash
sudo docker compose exec db psql -U postgres -d notiz \
  -c "SELECT current_database(), version();"
```

Here’s what each part does:

| Part | Meaning |
|---|---|
| `sudo` | Run the Docker command with administrator privileges. |
| `docker compose exec db` | Execute a command inside the already-running Compose service named `db`. |
| `psql` | Start PostgreSQL’s command-line client inside that container. |
| `-U postgres` | Connect as the database user `postgres`. |
| `-d notiz` | Connect to the database named `notiz`. |
| `-c "..."` | Execute this SQL statement, print the result, and exit. |
| `\` | Continue the shell command onto the next line. |

The SQL asks PostgreSQL for the current database name and its version.
Docker itself does not execute the SQL. Docker launches psql, and psql sends the query to PostgreSQL:

```txt
Your SSH terminal
    → Docker executes psql inside the db container
        → psql connects to PostgreSQL
            → PostgreSQL executes the SQL
```

Check PostGIS:

```bash
sudo docker compose exec db psql -U postgres -d notiz \
  -c "SELECT PostGIS_Version();"
```

Verify where Docker stores the database:

```bash
sudo docker inspect "$(sudo docker compose ps -q db)" \
  --format '{{range .Mounts}}{{println .Source "->" .Destination}}{{end}}'
```

One line must map your SSD’s `notiz-backend/postgres-data` directory to `/var/lib/postgresql/data`.

### 8. Verify automatic recovery after reboot

Note your deployment directory:

```bash
pwd
```

Then reboot:

```bash
sudo reboot
```

Reconnect, return to the directory printed by `pwd`, and run:

```bash
sudo docker compose ps
```

```bash
sudo docker compose exec db psql -U postgres -d notiz \
  -c "SELECT current_database(), PostGIS_Version();"
```

explanation:

a container isn’t a full virtual machine, and psql is a program inside the container, not the container itself.
```txt
Raspberry Pi
└── Docker
    └── db container
        ├── PostgreSQL server — runs continuously and stores data
        └── psql client — runs when you execute our command
```

## Parse Server locally/Docker

when database is healthy and PostGIS is working then the next step is to **run Parse Server locally on the Pi and connect it to PostgreSQL**.

This stage creates a development server accessible from the Pi itself. other code like Cloud Code, permissions, HTTPS, and Android connection will be added afterward.

### 1. Open your deployment directory

On the Pi, enter the existing `notiz-backend` directory on your SSD—the directory containing `compose.yaml`.

Check:

```bash
pwd
sudo docker compose ps
```

You should see your healthy database.

Back up the Compose configuration:

```bash
cp -a compose.yaml compose.before-parse.yaml
```

### 2. Generate separate Parse credentials

Create three new secret files. This block refuses to overwrite existing files:

```bash
(
  set -e
  set -o noclobber
  umask 077

  openssl rand -hex 32 > secrets/parse_db_password
  openssl rand -hex 32 > secrets/parse_master_key
  openssl rand -hex 32 > secrets/parse_client_key
)
```

Their purposes are:

| File | Purpose |
|---|---|
| `parse_db_password` | Parse’s database login |
| `parse_master_key` | Server administration; never put it in Android |
| `parse_client_key` | Identifies the Android client |

Keep the existing `postgres_password` file unchanged.

### 3. Create a database account for Parse

Copy this entire block. It passes the generated password to PostgreSQL without printing it:

```bash
{
  printf "\\set parse_password '%s'\n" "$(cat secrets/parse_db_password)"
  cat <<'SQL'
CREATE ROLE notiz_parse
  LOGIN
  PASSWORD :'parse_password'
  NOSUPERUSER
  NOCREATEDB
  NOCREATEROLE;

GRANT CONNECT ON DATABASE notiz TO notiz_parse;
GRANT USAGE, CREATE ON SCHEMA public TO notiz_parse;
SQL
} | sudo docker compose exec -T db \
  psql -U postgres -d notiz -v ON_ERROR_STOP=1
```

Expected output includes:

```text
CREATE ROLE
GRANT
GRANT
```

If it fails, stop and share the error. Do not regenerate the password.

### 4. Install Parse’s dependencies

We’ll use Node.js 24 inside Docker, which Parse lists as supported. [Parse compatibility documentation](https://github.com/parse-community/parse-server#nodejs)

Create the source directory:

```bash
mkdir -p parse
```

Run:

```bash
sudo docker run --rm \
  --user "$(id -u):$(id -g)" \
  --env HOME=/tmp \
  --mount "type=bind,source=$PWD/parse,target=/app" \
  --workdir /app \
  node:24-bookworm-slim \
  sh -c 'npm init -y && npm install --save-exact parse-server@latest express@5 @parse/fs-files-adapter@latest'
```
This command uses Docker to run Node.js and npm without requiring Node.js or npm to be installed directly on your computer.
This downloads the current stable packages and records their exact versions in `package.json` and `package-lock.json`.

The filesystem adapter will store uploaded files on your SSD. Its official package is `@parse/fs-files-adapter`. [Adapter documentation](https://github.com/parse-community/parse-server-fs-adapter)

### 5. Create the Parse startup file

```bash
nano parse/server.js
```

Paste:

```javascript
const fs = require('node:fs');
const express = require('express');
const { ParseServer } = require('parse-server');
const FSFilesAdapter = require('@parse/fs-files-adapter');

function secret(name) {
  const value = fs.readFileSync(`/run/secrets/${name}`, 'utf8').trim();
  if (!value) {
    throw new Error(`Missing secret: ${name}`);
  }
  return value;
}

async function main() {
  const password = encodeURIComponent(secret('parse_db_password'));

  const api = new ParseServer({
    appId: 'notiz-dev',
    appName: 'Notiz Development',
    masterKey: secret('parse_master_key'),
    clientKey: secret('parse_client_key'),
    logLevel: 'warn',

    databaseURI: `postgres://notiz_parse:${password}@db:5432/notiz`,

    serverURL: 'http://127.0.0.1:1337/parse',
    publicServerURL: 'http://127.0.0.1:1337/parse', //change this to 'http://192.168.2.200:1337/parse' for locall availability

    filesAdapter: new FSFilesAdapter({
      filesSubDirectory: '/app/files',
    }),

    allowClientClassCreation: false,
    maxUploadSize: '25mb',
  });

  await api.start();

  const app = express();
  app.disable('x-powered-by');
  app.use('/parse', api.app);

  app.listen(1337, '0.0.0.0', () => {
    console.log('Notiz Parse Server listening on port 1337');
  });
}

main().catch((error) => {
  console.error('Parse startup failed:', error.message);
  process.exit(1);
});
```

Save with **Ctrl+O**, **Enter**, then **Ctrl+X**.

The `notiz-dev` application ID deliberately identifies this new development environment. We’ll plan production identity and migration separately.

### 6. Create the Parse Docker image

```bash
nano parse/Dockerfile
```

Paste:

```dockerfile
FROM node:24-bookworm-slim

ENV NODE_ENV=production
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci --omit=dev && npm cache clean --force

COPY --chown=node:node server.js ./

RUN mkdir -p /app/files && chown node:node /app/files

USER node

EXPOSE 1337
CMD ["node", "server.js"]
```

Save and exit.

Create a file that excludes the temporary host dependency directory from Docker builds:

```bash
nano parse/.dockerignore
```

Paste:

```text
node_modules
npm-debug.log
```

Save and exit.

### 7. Prepare file-storage permissions

```bash
sudo mkdir -p parse-files
sudo chown 1000:1000 parse-files
sudo chmod 700 parse-files
```

UID `1000` is the `node` account used inside this image.

Allow the container’s non-root process to read its mounted secret files:

```bash
chmod 700 secrets
chmod 444 secrets/parse_db_password
chmod 444 secrets/parse_master_key
chmod 444 secrets/parse_client_key
```

The parent `secrets` directory remains accessible only to your host user and root. Only the selected files will be mounted into Parse.

### 8. Add Parse to Docker Compose

Rather than rewriting your working database configuration, create a Compose override file:

```bash
nano compose.override.yaml
```

Paste:

```yaml
services:
  parse:
    build:
      context: ./parse
    restart: unless-stopped
    init: true

    depends_on:
      db:
        condition: service_healthy

    ports:
      - "127.0.0.1:1337:1337"

    secrets:
      - parse_db_password
      - parse_master_key
      - parse_client_key

    volumes:
      - type: bind
        source: ./parse-files
        target: /app/files
        bind:
          create_host_path: false

    healthcheck:
      test:
        - CMD
        - node
        - -e
        - "fetch('http://127.0.0.1:1337/parse/health').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"
      interval: 15s
      timeout: 5s
      retries: 12
      start_period: 60s

    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

secrets:
  parse_db_password:
    file: ./secrets/parse_db_password
  parse_master_key:
    file: ./secrets/parse_master_key
  parse_client_key:
    file: ./secrets/parse_client_key
```

Save and exit.

Docker Compose automatically combines this file with `compose.yaml`. Binding port 1337 to `127.0.0.1` keeps this unfinished backend accessible only through the Pi itself.

### 9. Build and start Parse

Validate:

```bash
sudo docker compose config --quiet
```

Then:

```bash
sudo docker compose up -d --build parse
```

Check:

```bash
sudo docker compose ps
```

Both services should eventually show **healthy**.

If Parse is restarting or unhealthy:

```bash
sudo docker compose logs --tail=80 parse
```

Stop here if startup fails; 

### 10. Test the API and database connection

Run this **on the Pi**:

```bash
curl -i http://127.0.0.1:1337/parse/health
```

Expected: HTTP `200` and a response containing:

```json
{"status":"ok"}
```

Check whether Parse created its database tables:

```bash
sudo docker compose exec db psql -U postgres -d notiz \
  -c "SELECT tablename, tableowner FROM pg_tables WHERE schemaname = 'public' ORDER BY tablename;"
```

You should see Parse tables owned by `notiz_parse`, alongside PostGIS’s existing objects.

Record the installed package versions:

```bash
sudo docker compose exec parse npm ls --depth=0
```

### Preapre Parse server for Notiz Cloud Code

### 1. Prepare the Cloud Code directory — on the Pi

Inside your existing `notiz-backend` directory, run:

```bash
mkdir -p parse/cloud
cp -a parse/server.js parse/server.before-cloud.js
cp -a parse/Dockerfile parse/Dockerfile.before-cloud
pwd
```

Keep the path printed by `pwd` for the next step.

### 2. Copy Cloud Code — from your Mac

Your project already contains the backend file:

[backend/cloud/main.js](/Notiz/backend/cloud/main.js)

Open a **separate terminal on your Mac**, outside the Pi’s SSH session.

Run this command after replacing both placeholders:

```bash
scp "/Notiz/backend/cloud/main.js" \
  YOUR_SSH_DESTINATION:YOUR_BACKEND_DIRECTORY/parse/cloud/main.js
```

Replace:

- `YOUR_SSH_DESTINATION` with the username and hostname/IP you use for SSH.
- `YOUR_BACKEND_DIRECTORY` with the full directory printed by `pwd`.

If your SSH connection uses a custom port, add `-P PORT_NUMBER` to `scp`.

### 3. Verify the transferred file — on the Pi

Return to your Pi’s SSH session and run:

```bash
ls -lh parse/cloud/main.js
```

Check that it contains the expected functions:

```bash
grep -n 'Parse.Cloud.define' parse/cloud/main.js
```

You should see definitions for:

- `getAttachmentKey`
- `SAVE_SYNCED_OBJECT_FUNCTION`, whose value is `saveSyncedObject`
- `deleteAccount`

I checked this repository file: its only explicit module dependency is Node’s built-in `crypto`, so no additional package is needed for this Cloud Code.

### 4. Tell Parse where to load Cloud Code

Open:

```bash
nano parse/server.js
```

Inside the `new ParseServer({ ... })` configuration, add:

```javascript
cloud: '/app/cloud/main.js',
```

For example:

```javascript
const api = new ParseServer({
  appId: 'notiz-dev',
  appName: 'Notiz Development',
  cloud: '/app/cloud/main.js',
  masterKey: secret('parse_master_key'),
  clientKey: secret('parse_client_key'),

  // Keep the remaining existing settings.
});
```

**Add the one setting to your existing file; do not replace the full configuration with this shortened example.**

The `cloud` option tells Parse which file to execute to register your functions and database triggers. [Parse Cloud Code configuration](https://docs.parseplatform.org/parse-server/guide/)

Save and exit.

### 5. Include Cloud Code in the Docker image

Open:

```bash
nano parse/Dockerfile
```

Immediately after:

```dockerfile
COPY --chown=node:node server.js ./
```

Add:

```dockerfile
COPY --chown=node:node cloud/ ./cloud/
```

Save and exit.

Cloud Code will now be included in each rebuilt Parse image.

### 6. Check syntax and rebuild

Check the transferred JavaScript using the running container:

```bash
sudo docker compose exec -T parse node --check < parse/cloud/main.js
```

Check the updated startup file:

```bash
sudo docker compose exec -T parse node --check < parse/server.js
```

No output means the syntax checks passed.

Rebuild and deploy Parse:

```bash
sudo docker compose up -d --build --no-deps parse
```

Check:

```bash
sudo docker compose ps
sudo docker compose logs --tail=60 parse
```

Parse should become healthy without startup errors.

### 7. Verify that the functions require authentication

Run the following block on the Pi, from the deployment directory:

```bash
sudo docker compose exec -T parse node <<'NODE'
const fs = require('node:fs');

async function main() {
  const clientKey = fs
    .readFileSync('/run/secrets/parse_client_key', 'utf8')
    .trim();

  for (const name of ['getAttachmentKey', 'saveSyncedObject']) {
    const response = await fetch(
      `http://127.0.0.1:1337/parse/functions/${name}`,
      {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'X-Parse-Application-Id': 'notiz-dev',
          'X-Parse-Client-Key': clientKey,
        },
        body: '{}',
      }
    );

    console.log(name, response.status, await response.text());
  }
}

main().catch(error => {
  console.error(error.message);
  process.exit(1);
});
NODE
```

These requests deliberately contain **no user session**.

The expected result is an authentication-related rejection for both functions. The exact wording may vary, but it should indicate that a user must be authenticated.

- **Authentication required:** expected.
- **Invalid function / function not found:** Cloud Code was not registered correctly.
- **Unauthorized application/key:** the request failed before reaching the function, so registration is not yet verified.

This check does not create notes, generate attachment keys, or delete accounts.

## Setup database Scheema

Those are the expected responses: **both Cloud Functions are loaded and require login**.

Next, we’ll create the six application classes, configure their permissions, and install the indexes that synchronization requires.

Run everything below **on the Pi, inside your `notiz-backend` directory**. Keep the server bound to `127.0.0.1` during this setup.

### 1. Back up the database

```bash
mkdir -p backups
chmod 700 backups
```

```bash
(
  set -e
  umask 077
  sudo docker compose exec -T db pg_dump -U postgres -d notiz -Fc \
    > "backups/before-schema-$(date +%Y%m%d-%H%M%S).dump"
)
```

Check that a backup file was created:

```bash
ls -lh backups
```

If the backup command reports an error, stop before proceeding.

### 2. Create the schema setup script

I checked your Android code as well as the backend README. The script includes the extra fields used by the app: note timestamps and the user’s display name and privacy-policy acceptance fields.

```bash
mkdir -p scripts
nano scripts/setup-schema.js
```

Paste this:

```javascript
const fs = require('node:fs');
const { isDeepStrictEqual } = require('node:util');

const base = 'http://127.0.0.1:1337/parse';
const masterKey = fs
  .readFileSync('/run/secrets/parse_master_key', 'utf8')
  .trim();

const field = type => ({ type });
const owner = { type: 'Pointer', targetClass: '_User' };

function permissions(authenticated) {
  const result = {};
  for (const operation of [
    'find', 'get', 'count', 'create', 'update', 'delete',
  ]) {
    result[operation] = authenticated
      ? { requiresAuthentication: true }
      : {};
  }
  result.addField = {};
  return result;
}

const definitions = {

  UserProfile: {
    owner,
    user: owner,
    displayName: field('String'),
    avatar: field('File'),
  },

  AccountDeletion: {
    ownerId: field('String'),
    requestedAt: field('Date'),
    lastCheckedAt: field('Date'),
    completedAt: field('Date'),
    lastError: field('String'),
  },

  OwnedFile: {
    ownerId: field('String'),
    uploadToken: field('String'),
    fileName: field('String'),
    file: field('File'),
    pending: field('Boolean'),
    deleted: field('Boolean'),
  },

  Note: {
    owner,
    clientId: field('String'),
    title: field('String'),
    document: field('Object'),
    revision: field('Number'),
    isPinned: field('Boolean'),
    isArchived: field('Boolean'),
    isDeleted: field('Boolean'),
    isPermanentlyDeleted: field('Boolean'),
    deletedAt: field('Date'),
    color: field('Number'),
    clientCreatedAt: field('Date'),
    clientUpdatedAt: field('Date'),
  },

  Label: {
    owner,
    clientId: field('String'),
    name: field('String'),
    revision: field('Number'),
    isDeleted: field('Boolean'),
    deletedAt: field('Date'),
  },

  Attachment: {
    owner,
    clientId: field('String'),
    fileName: field('String'),
    mimeType: field('String'),
    sha256: field('String'),
    ciphertextSha256: field('String'),
    byteSize: field('Number'),
    revision: field('Number'),
    isDeleted: field('Boolean'),
    noteIds: field('Array'),
    encryptionVersion: field('Number'),
    nonce: field('String'),
    file: field('File'),
  },

  SyncSecret: {
    owner,
    version: field('Number'),
    keyMaterial: field('String'),
  },

  SyncLock: {
    owner,
    key: field('String'),
    expiresAt: field('Date'),
  },

  _User: {
    displayName: field('String'),
    googleEmail: field('String'),
    privacyPolicyVersion: field('String'),
    privacyAcceptedAt: field('Date'),
  },
};

async function api(method, path, body) {
  const response = await fetch(`${base}${path}`, {
    method,
    headers: {
      'Content-Type': 'application/json',
      'X-Parse-Application-Id': 'notiz-dev',
      'X-Parse-Master-Key': masterKey,
    },
    body: body === undefined ? undefined : JSON.stringify(body),
  });

  const result = await response.json();

  if (!response.ok) {
    throw new Error(
      `${method} ${path}: ${result.code} ${result.error}`
    );
  }

  return result;
}

function checkFields(name, existing, expected) {
  for (const [key, spec] of Object.entries(expected)) {
    const actual = existing[key];
    if (!actual) continue;

    if (
      actual.type !== spec.type ||
      actual.targetClass !== spec.targetClass
    ) {
      throw new Error(`Field type mismatch: ${name}.${key}`);
    }
  }
}

async function main() {
  const inventory = await api('GET', '/schemas');
  const existing = new Map(
    inventory.results.map(schema => [schema.className, schema])
  );

  // Check all existing field types before making any changes.
  for (const [name, fields] of Object.entries(definitions)) {
    checkFields(name, existing.get(name)?.fields || {}, fields);
  }

  for (const [name, fields] of Object.entries(definitions)) {
    const current = existing.get(name);
    let clp;

    if (name === '_User') {
      clp = {
        ...(current?.classLevelPermissions || {}),
        find: {},
        count: {},
        get: { requiresAuthentication: true },
        create: { '*': true },
        update: { requiresAuthentication: true },
        delete: {},
        addField: {},
      };
    } else {
      const internal = [
        'SyncSecret',
        'SyncLock',
        'AccountDeletion',
        'OwnedFile',
      ].includes(name);

      clp = permissions(!internal);

      if (name === 'Note' || name === 'Label') {
        clp.create = {};
        clp.update = {};
        clp.delete = {};
      }
    }

    const missingFields = Object.fromEntries(
      Object.entries(fields).filter(
        ([key]) => !current?.fields?.[key]
      )
    );

    await api(current ? 'PUT' : 'POST', `/schemas/${name}`, {
      fields: missingFields,
      classLevelPermissions: clp,
    });

    const saved = await api('GET', `/schemas/${name}`);
    checkFields(name, saved.fields, fields);

    for (const key of Object.keys(fields)) {
      if (!saved.fields[key]) {
        throw new Error(`Missing field after setup: ${name}.${key}`);
      }
    }

    for (const [operation, expected] of Object.entries(clp)) {
      if (!isDeepStrictEqual(
        saved.classLevelPermissions[operation],
        expected
      )) {
        throw new Error(
          `Permission verification failed: ${name}.${operation}`
        );
      }
    }

    console.log(`${name}: fields and permissions verified`);
  }
}

main().catch(error => {
  console.error(error.message);
  process.exit(1);
});
```

Save and exit.

This script:

- Creates missing classes and fields.
- Refuses to change an existing field to a different type.
- Requires login for ordinary application-class operations.
- Denies all client operations on `SyncSecret` and `SyncLock`.
- Allows signup while restricting user queries and updates.
- Reads back the configuration to verify it.

Your Cloud Code and object ACLs provide the additional owner restrictions. We’ll test those with two accounts afterward.

(this file is added letter)
Add the six new PostgreSQL indexes
```bash
nano scripts/setup-indexes.sql
```

```bash
CREATE UNIQUE INDEX IF NOT EXISTS notiz_deletion_owner_uq
  ON public."AccountDeletion" ("ownerId");

CREATE INDEX IF NOT EXISTS notiz_deletion_checked_idx
  ON public."AccountDeletion" ("lastCheckedAt");

CREATE UNIQUE INDEX IF NOT EXISTS notiz_ownedfile_token_uq
  ON public."OwnedFile" ("uploadToken");

CREATE UNIQUE INDEX IF NOT EXISTS notiz_ownedfile_name_uq
  ON public."OwnedFile" ("fileName");

CREATE INDEX IF NOT EXISTS notiz_ownedfile_pending_idx
  ON public."OwnedFile" ("ownerId", "pending");

CREATE INDEX IF NOT EXISTS notiz_ownedfile_deleted_idx
  ON public."OwnedFile" ("ownerId", "deleted");
```
Save and exit.


### 3. Run the schema script

```bash
sudo docker compose exec -T parse node < scripts/setup-schema.js
```

Expected output:

```text
UserProfile: fields and permissions verified
Note: fields and permissions verified
Label: fields and permissions verified
Attachment: fields and permissions verified
SyncSecret: fields and permissions verified
SyncLock: fields and permissions verified
_User: fields and permissions verified
```

**If an error appears, stop before proceeding.** The script can be rerun after correcting a problem; it does not delete existing classes or data.

### 4. Create the PostgreSQL indexes

We’ll maintain these indexes explicitly in SQL. Parse’s PostgreSQL adapter stores pointer values in their named columns, so the owner indexes use `"owner"`. [Parse 9.10.0 PostgreSQL implementation](https://raw.githubusercontent.com/parse-community/parse-server/9.10.0/src/Adapters/Storage/Postgres/PostgresStorageAdapter.js)

```bash
nano scripts/setup-indexes.sql
```

Paste:

```sql
BEGIN;

SET LOCAL ROLE notiz_parse;

CREATE UNIQUE INDEX IF NOT EXISTS notiz_profile_user_uq
  ON public."UserProfile" ("user");

CREATE UNIQUE INDEX IF NOT EXISTS notiz_note_owner_client_uq
  ON public."Note" ("owner", "clientId");

CREATE INDEX IF NOT EXISTS notiz_note_sync_idx
  ON public."Note" ("owner", "updatedAt", "objectId");

CREATE INDEX IF NOT EXISTS notiz_note_deleted_idx
  ON public."Note" ("owner", "isDeleted", "updatedAt");

CREATE UNIQUE INDEX IF NOT EXISTS notiz_label_owner_client_uq
  ON public."Label" ("owner", "clientId");

CREATE INDEX IF NOT EXISTS notiz_label_sync_idx
  ON public."Label" ("owner", "updatedAt", "objectId");

CREATE UNIQUE INDEX IF NOT EXISTS notiz_attachment_owner_client_uq
  ON public."Attachment" ("owner", "clientId");

CREATE UNIQUE INDEX IF NOT EXISTS notiz_attachment_owner_hash_uq
  ON public."Attachment" ("owner", "sha256");

CREATE INDEX IF NOT EXISTS notiz_attachment_sync_idx
  ON public."Attachment" ("owner", "updatedAt");

CREATE UNIQUE INDEX IF NOT EXISTS notiz_secret_owner_version_uq
  ON public."SyncSecret" ("owner", "version");

CREATE UNIQUE INDEX IF NOT EXISTS notiz_lock_key_uq
  ON public."SyncLock" ("key");

CREATE INDEX IF NOT EXISTS notiz_lock_expiry_idx
  ON public."SyncLock" ("expiresAt");

COMMIT;
```

Save and exit.

The most critical index is **`notiz_lock_key_uq`**. It prevents two synchronization operations from acquiring the same lock simultaneously.

Run:

```bash
sudo docker compose exec -T db \
  psql -U postgres -d notiz -v ON_ERROR_STOP=1 \
  < scripts/setup-indexes.sql
```

Expected: `BEGIN`, `SET`, twelve `CREATE INDEX` messages, and `COMMIT`.

The transaction rolls back these index changes if a statement fails. If duplicate data prevents a unique index from being created, share the error rather than deleting records.

### 5. Verify the installed indexes

```bash
sudo docker compose exec db psql -U postgres -d notiz -c "
SELECT tablename, indexname, indexdef
FROM pg_indexes
WHERE schemaname = 'public'
  AND starts_with(indexname, 'notiz_')
ORDER BY tablename, indexname;
"
```

You should see **12 rows**. Seven should contain `CREATE UNIQUE INDEX`, including:

```text
notiz_lock_key_uq
```

These are PostgreSQL-managed indexes; keep the SQL script as part of your deployment configuration.

### 6. Check that Parse is still healthy

```bash
sudo docker compose ps
curl -sS http://127.0.0.1:1337/parse/health
```

Expected health response:

```json
{"status":"ok"}
```
 