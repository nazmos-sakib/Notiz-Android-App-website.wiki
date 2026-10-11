# Pi backend deployment and recovery

Reviewed 2026-10-10. **This is a source-backed handover checklist, not yet a verified executable Pi runbook.** The maintainer confirms a local Pi-based server. Its deployment files are not in this repository; fill the inventory before using this document for a production rollout or disaster recovery.

## Confirmed facts

- Main Android endpoint: `https://notiz.mrfirebase.dev/parse/`.
- Backend software: Parse Server, self-hosted on a local Pi-based computer.
- Version-controlled application logic: [main.js](../backend/cloud/main.js) and [account-lifecycle.js](../backend/cloud/account-lifecycle.js); deploy them together.
- Required database/classes/indexes: [backend contract](../backend/README.md), implemented by [schema setup](../backend/scripts/README.md).
- Required recurring application job: `retryAccountDeletion`, intended hourly. Its source registration does not prove it is scheduled on the Pi.

## Deployment inventory to complete on the server

Record configuration locations and access owners, never secret values.

| Item | Current evidence / required record |
|---|---|
| Physical host, OS, architecture, operator | Pi-based computer confirmed; exact details and contact needed |
| Server repository and source revision | Needed; this repo only contains Cloud Code/tools |
| Runtime and Parse Server version | Needed; Android SDK version does not establish server version |
| Service/container manager and name | Needed; do not assume Docker or systemd |
| Working directory, startup/restart/status commands | Needed from actual deployment |
| Public DNS, TLS termination and renewal | Endpoint known; ingress/reverse proxy/tunnel and certificate process needed |
| LAN address/port and firewall | Debug code permits one LAN endpoint; actual deployment topology still needs verification |
| MongoDB version, host/database, data volume | Needed; schema tooling assumes MongoDB, but actual deployment must be inspected |
| File adapter and physical storage location | Needed; critical to deletion and restore |
| Environment/secret store and authorized access | Needed for app/master/client configuration, database, mail and OAuth settings |
| Cloud Code load path and deployed checksum/revision | Needed for both files |
| Scheduler and last successful deletion job | Needed; include invocation mechanism and failure alerts |
| Backups, encryption, retention, off-host destination | Needed for database, files, keys and configuration |
| Monitoring and disk/power/network handling | Needed; include TLS expiry, available storage and job failures |
| Recovery point/time targets and last restore drill | Not measured in this handover |
| Android store artifact and compatible backend revision | Maintainer reports v1.1 released; exact mapping needed |

Read configuration locally and redact it before sharing. Inspect the discovered service definition or deployment manifest; do not paste an entire environment dump. Store reusable deployment files in a version-controlled server repository with an example configuration containing placeholders.

## Deployment sequence

1. Identify the intended development or production target, current server version, active Cloud Code revision and compatible Android versions. Record the intended new revision.
2. Verify a recent, consistent database-and-file backup and the restoration procedure. Preserve encryption keys and deletion records with the database.
3. Exercise the change on an isolated development deployment. Follow [schema administration](../backend/scripts/README.md) when schema/index changes are required; verify all unique indexes and CLPs. A partial setup is not success.
4. Transfer/load **both** Cloud Code files through the discovered deployment mechanism. Use the actual service's documented restart/reload command. No command is supplied here because the manager and load path have not been inspected.
5. Verify SDK-compatible authentication, Google audience, mail setup, HTTPS URL/path, file limits and file hooks. Confirm client schema creation is disabled and internal classes are inaccessible to clients.
6. Configure and verify the hourly deletion job through the actual scheduler. Record last execution, outcome and how failed runs are detected.
7. Run the [live and two-device checks](TWO_DEVICE_TESTING.md) on development first; use synthetic smoke checks appropriate to the production release procedure after rollout. Record environment, app/backend revisions and results.
8. Monitor error categories, latency, storage capacity and deletion backlog. Retain previous code/configuration plus release evidence.

Do not apply development schema setup blindly to an existing production database. It replaces class permissions and can leave partial setup if an index conflicts.

## Outage diagnosis

Work inward: client network/endpoint → DNS/TLS ingress → local Pi reachability/power → Parse process → database/file storage → Cloud Code/auth configuration. A server responding does not establish that file writes or deletion jobs work.

Use the actual service's status/log command after identifying its name. Record timing/error categories without exporting user content. Compare current deployment revision with the last known good one. If only one account/device fails, start with [client troubleshooting](TROUBLESHOOTING.md) before changing server-wide settings.

## Backup and restoration procedure to operationalize

A recoverable set includes MongoDB content (including `_User`, encryption keys, ownership and deletion state), physical attachment bytes, matching Cloud Code, and access to the deployment configuration/secrets. A database dump alone may omit files, depending on the storage adapter. Determine adapter behavior before selecting commands.

1. Record consistency method: maintenance window/write quiescence or a database/storage-supported consistent snapshot. Record tools, versions, exact commands and exit checks in the completed server runbook.
2. Save encrypted backups off the Pi and record retention/access ownership. Verify the backup can be read without exposing its contents in logs.
3. Restore first to an isolated deployment using matching code/configuration and a separate URL/application. Keep production clients away from the restored copy.
4. Validate schema/indexes, authentication, note counts, synthetic attachment decryption/hashes, two-device changes and deletion. Confirm the scheduler works in isolation.
5. Measure recovery time and data loss window. Record the last successfully tested backup and evidence.
6. For a real recovery, reconcile permanent account deletions and file deletions since the snapshot before reconnecting clients. An older database snapshot can resurrect deleted accounts/data; retaining only a recent Android client does not prevent this.
7. Reopen access through the documented cutover process, monitor failures and securely retire the isolated drill copy.

Do not invent `mongodump`, volume-copy or container commands without knowing the running database, authentication and storage layout. Exact commands, operator access and a successful restore drill are outstanding requirements.

## Rollback

Use the previous Cloud Code bundle only if it remains compatible with existing client/schema/data. Do not downgrade Room or delete user databases. Backend rollback must preserve revision checks, deletion intents and file provenance. For Android, ship a forward release with a valid higher version code rather than attempting an in-place version downgrade.

There is no documented remote-sync kill switch in this checkout. If an incident requires containment, identify a concrete server-side control and its effect on clients before acting; do not assume a feature flag exists. See [operations](release/OPERATIONS.md) for incident coordination.

## Completion record

Fill in: operator; verification date; server repository/revision; service commands; Cloud Code checksums; schema/index evidence; scheduler evidence; backup ID; restore environment; measured recovery time; unresolved issues. Until these are recorded, the application architecture is documented but operational recovery is not fully handed over.
