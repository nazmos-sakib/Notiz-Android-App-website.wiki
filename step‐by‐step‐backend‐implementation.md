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

### 1. Check for an existing Docker installation**

```bash
docker --version
```

```bash
dpkg -l docker.io docker-compose docker-doc podman-docker containerd runc 2>/dev/null
```

If Docker already works or any listed package has `ii` at the start of its row, send the output before continuing. This avoids replacing an existing installation.

Otherwise, continue.

### 2. Install the repository prerequisites**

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

### 3. Add Docker’s Debian repository**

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

### 4. Make Docker depend on the SSD**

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

### 5. Enable automatic startup**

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

### 6. Verify Docker and Compose**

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

### 7. Verify startup after a reboot**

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

### 1. Select your actual SSD mount point**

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

### 2. Create the deployment directory**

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

### 3. Generate the database administrator password**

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

### 4. Create the database image configuration**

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

### 5. Create the Docker Compose configuration**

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

### 6. Build and start the database**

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



**7. Verify the database and storage**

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

**8. Verify automatic recovery after reboot**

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