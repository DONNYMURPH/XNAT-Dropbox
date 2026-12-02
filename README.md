# DICOM dropbox

Windows/Mac network shares (SMB) where people drop DICOM studies. Each study is sent with
`dcmsend` to CTP, which forwards it to XNAT.

One image runs both containers in one pod: `samba` (file server) and `watcher` (sender).

## What users see

Each project has its own share, e.g. `\\<server>\brain` (Mac: `smb://<server>/brain`):

| path | what it is |
|---|---|
| `inbox/` | Drop a study folder (or loose `.dcm` files) here. It is sent once nothing in it has changed for 2 minutes, then removed. |
| `failed/` | Anything that could not be sent, with `FAILED_REASON.txt`. To retry, move the folder back into `inbox/`. |
| `upload_log.csv` | One row per study: time, status (SENT/FAILED), **patient name, patient ID**, accession, study date, description, modality, image count. |

People only see and open the shares they are assigned to. Admin users (marked `*`)
can open every share, plus a read-only `admin-logs` share.

## Admin tasks (all in Rancher, no restart needed, applies in ~1 min)

* **New share:** Storage → ConfigMaps → `dicom-dropbox-shares` → Edit → add a line (e.g. `cardiac`).
* **New user / change access / change password:** Storage → Secrets → `dicom-dropbox-users` → Edit `users.conf`:
  Removing a user or changing a password immediately disconnects their open sessions.

## Logs

All logs are on the volume under `/data/.system/logs/`, which the admin sees as the `admin-logs` share:

| file | contents |
|---|---|
| `audit/access-YYYY-MM-DD.log` | Every connect, disconnect, file open, rename, delete and mkdir: `user\|client IP\|client name\|share\|action\|ok/fail\|path` |
| `audit/smbd-YYYY-MM-DD.log` | Logins (successful and failed, with user and IP) and server events |
| `upload_log_all.csv` | All shares' upload logs combined. This is the authoritative copy: users can edit the per-share copy. |

## Files

| file | purpose |
|---|---|
| `dockerfile`, `entrypoint.sh` | the image; `entrypoint.sh samba` or `entrypoint.sh watcher` |
| `samba_server.py` | builds `smb.conf` and Samba users from the ConfigMap/Secret, runs smbd, writes audit logs, live-reloads config |
| `watcher.py` | scans every `shares/*/inbox`, sends to CTP, writes `upload_log.csv`, moves failures to `failed/` |

Volume layout:

```
/data/shares/<share>/{inbox,failed,upload_log.csv}
/data/.system/processing/<share>/  (being sent; re-queued to inbox automatically if the pod restarts mid-send)
/data/.system/logs/                (audit + combined upload logs)
```
