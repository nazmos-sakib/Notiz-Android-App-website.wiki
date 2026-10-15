Parse exposes an API for starting jobs, but scheduling requires an external scheduler. We’ll use the Pi’s systemd timer and check the job’s completion status. [Parse Cloud Jobs documentation](https://docs.parseplatform.org/cloudcode/guide/#cloud-jobs)

Run everything below **on the Pi, inside `notiz-backend`**.

**1. Create the job runner**

```bash
mkdir -p parse/scripts
nano parse/scripts/retry-account-deletion.js
```

Paste:

```javascript
const fs = require('node:fs');

const base = 'http://127.0.0.1:1337/parse';
const headers = {
  'Content-Type': 'application/json',
  'X-Parse-Application-Id': 'notiz-dev',
  'X-Parse-Master-Key': fs
    .readFileSync('/run/secrets/parse_master_key', 'utf8')
    .trim(),
};

async function request(path, method = 'GET', body) {
  const response = await fetch(`${base}${path}`, {
    method,
    headers,
    signal: AbortSignal.timeout(15000),
    body: body === undefined ? undefined : JSON.stringify(body),
  });

  if (!response.ok) {
    throw new Error(`${method} ${path}: HTTP ${response.status}`);
  }

  return response;
}

async function main() {
  const started = await request('/jobs/retryAccountDeletion', 'POST', {});
  const jobId = started.headers.get('x-parse-job-status-id');

  if (!jobId) throw new Error('Parse returned no job status ID');

  console.log(`Started retryAccountDeletion: ${jobId}`);

  const deadline = Date.now() + 10 * 60 * 1000;

  while (Date.now() < deadline) {
    const response = await request(
      `/classes/_JobStatus/${encodeURIComponent(jobId)}`
    );
    const job = await response.json();

    if (job.status === 'failed') {
      throw new Error(`Job ${jobId} failed; inspect Parse job status`);
    }

    if (job.status === 'succeeded') {
      console.log(`Job ${jobId} completed successfully`);

      // The Cloud Job catches individual account-cleanup errors.
      // Check their receipts separately instead of assuming all were cleared.
      const params = new URLSearchParams({
        where: JSON.stringify({ lastError: { $exists: true } }),
        count: '1',
        limit: '0',
      });

      const receipts = await request(`/classes/AccountDeletion?${params}`);
      const result = await receipts.json();

      if (result.count > 0) {
        throw new Error(
          `${result.count} deletion record(s) still report cleanup errors`
        );
      }

      console.log('No outstanding deletion errors');
      return;
    }

    await new Promise(resolve => setTimeout(resolve, 5000));
  }

  throw new Error(
    'Timed out waiting for completion; the server job may still be running'
  );
}

main().catch(error => {
  console.error(`FAIL: ${error.message}`);
  process.exitCode = 1;
});
```

Save and exit.

The master key is read inside the container. It is not placed in the timer configuration or printed.

**2. Include the runner in the Parse image**

```bash
nano parse/Dockerfile
```

Immediately after the existing Cloud Code copy:

```dockerfile
COPY --chown=node:node cloud/ ./cloud/
```

add:

```dockerfile
COPY --chown=node:node scripts/ ./scripts/
```

Save and exit.

Check syntax:

```bash
sudo docker compose exec -T parse node --check \
  < parse/scripts/retry-account-deletion.js
```

Rebuild:

```bash
sudo docker compose up -d --build --no-deps parse
```

Wait until Parse is healthy:

```bash
sudo docker compose ps
```

**3. Test the job manually**

```bash
sudo docker compose exec -T parse node \
  /app/scripts/retry-account-deletion.js
```

On this fresh database, expect:

```text
Started retryAccountDeletion: ...
Job ... completed successfully
No outstanding deletion errors
```

If this fails, stop and send the output before creating the timer.

An empty successful run verifies that the job is registered and callable. We’ll test actual deletion recovery separately.

**4. Find the paths for systemd**

```bash
pwd
command -v docker
```

Record both outputs.

**5. Create the systemd service**

```bash
sudo nano /etc/systemd/system/notiz-account-deletion.service
```

Paste:

```ini
[Unit]
Description=Retry Notiz account deletion
Requires=docker.service
After=docker.service

[Service]
Type=oneshot
WorkingDirectory=YOUR_BACKEND_DIRECTORY
ExecStart=/usr/bin/docker compose exec -T parse node /app/scripts/retry-account-deletion.js
TimeoutStartSec=12min
```

Replace:

- `YOUR_BACKEND_DIRECTORY` with the full path printed by `pwd`.
- `/usr/bin/docker` if `command -v docker` printed a different path.

For example, the directory must be the actual directory containing your Compose files. Do not paste a guessed SSD path.

Save and exit.

**6. Create the hourly timer**

```bash
sudo nano /etc/systemd/system/notiz-account-deletion.timer
```

Paste:

```ini
[Unit]
Description=Run Notiz account deletion recovery hourly

[Timer]
OnCalendar=hourly
Persistent=true
RandomizedDelaySec=3min
Unit=notiz-account-deletion.service

[Install]
WantedBy=timers.target
```

Save and exit.

This schedules an hourly run, with a small delay, and catches up on a missed scheduled run after the timer becomes active again.

**7. Test the service before enabling the timer**

```bash
sudo systemctl daemon-reload
sudo systemctl start notiz-account-deletion.service
```

Inspect the result:

```bash
sudo systemctl show notiz-account-deletion.service \
  -p Result -p ExecMainStatus
```

Expected:

```text
Result=success
ExecMainStatus=0
```

Read its log:

```bash
sudo journalctl -u notiz-account-deletion.service \
  -n 30 --no-pager
```

A successful one-shot service normally becomes **inactive after completing**. That is expected; the timer starts it again later.

**8. Enable the hourly schedule**

Only after the service test succeeds:

```bash
sudo systemctl enable --now notiz-account-deletion.timer
```

Verify:

```bash
sudo systemctl list-timers --all notiz-account-deletion.timer
```

You should see a scheduled next run.

If it still shows zero timers or a command fails, send:
```bash
sudo systemctl status notiz-account-deletion.timer --no-pager -l
```