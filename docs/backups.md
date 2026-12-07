# Backup approach

Backups here follow one idea: a copy that lives only on the server is not a backup. This page says what exists, what was verified and what is still ahead.

## What is backed up

- The n8n and application database (a database dump).
- The Docker Compose file and the server's configuration.
- n8n's data folder.
- The secrets file, **only inside the encrypted copy.**

## The layers

| Layer | What it does | Status |
|---|---|---|
| Host server backups | The cloud host's own automated daily server backups, plus the practice of taking a one-off snapshot before any big change | In place |
| Nightly local backup | A script on the server dumps the database, packs the configuration and keeps the last seven days | In place, runs every night |
| Encrypted off-site copy | The same nightly run also sends a copy to a private storage bucket. Files are encrypted on the server before they leave it, so the bucket holds only scrambled names and contents. The bucket has a retention lock and uses an access key limited to that one bucket | In place |
| Restore test | The off-site copy was pulled back, unlocked and checked. It passed on the day it was set up (the database came back with all of its tables) | Done once, 2026-11-23 |
| Quarterly restore test | Repeat the restore test every three months | Scheduled; first one due around late February 2027 |
| Written restore guide | A plain-English guide with no passwords in it, kept in the owner's own backup folder | In place |
| Agent server data in the nightly backup | The dedicated agent server's data folder joins the same encrypted routine | Planned |

## Next improvements

- A restore test was passed once. It is not yet a routine, which is why quarterly tests are scheduled.
- The off-site key can write. It is limited to one bucket and the bucket has a retention lock, so old copies cannot be deleted early, but a stricter upload-only key is a further improvement.
- Spreadsheets and Drive folders are the system of record, and Google keeps their version history. They are not duplicated into the server backups.
- Recovery depends on the encryption password and on n8n's encryption key being in the password manager. Without them a copy cannot be unlocked. That is intended.

## How a restore works, in outline

1. Create a fresh server with the same layout and bring the stack up from the saved Compose file.
2. Fetch the latest encrypted copy from the bucket and unlock it with the encryption password.
3. Restore the database and n8n data.
4. Re-attach secrets from the password manager, point Meta's webhook at the new endpoint and publish the newest workflow.
5. Send a test message from the owner's phone and a test through the model gateway.

Step by step detail is in the [operations runbook](operations-runbook.md).
