# Operations runbook

How MASTER ALFRED is watched, changed, recovered and kept honest. Written for the owner and for anyone who might one day take it over.

## Monitoring

| What | How |
|---|---|
| Did a workflow run fail? | Failed runs are kept in n8n's execution list. The owner also sees a short failure message in the WhatsApp reply. Successful runs are not kept, by design. |
| Did the model answer? | Every reply names the model and the reason. A model failure is stated, not hidden. |
| Is the server healthy? | A scheduled weekly security check and audit reviews the server, accounts and the assistants' access. |
| Did last night's backup run? | The nightly backup writes a log. A bad run is reviewed the next day. |
| Is the model gateway reachable? | A "hello" request through the gateway is part of the quarterly restore check. |

Automated alerting on failed runs is on the [roadmap](roadmap.md).

## Changing a workflow

1. Build the new version as a new file and test it offline against mocked Meta and model services. See [testing](testing.md).
2. Import it into n8n as a new workflow. It saves unpublished.
3. Fill the placeholders (webhook verification value, signing value, Apps Script address). Credentials are attached inside n8n.
4. Publish the new version and unpublish the old one.
5. Test from the owner's phone.
6. Export the working version, remove secrets, and commit it here with a changelog entry.

**Undo is always the same:** unpublish the new version, publish the previous one. Each version page says which one that is.

Before changing the server's configuration, the old file is copied with a dated name so it can be put back.

## Rotating a secret

1. Create the new value in the password manager.
2. Update it on the server and recreate the affected container.
3. Update the credential inside n8n.
4. Test with one message.
5. Delete the old value.

## When a model is retired or fails

Models are called by alias on the gateway. Change the alias to a new model in the gateway's config and restart the gateway. No workflow edits are needed. This was done once, in a single line, when a provider retired a model.

## Restoring

See [backups](backups.md) for what exists. In outline: new server, stack from the saved Compose file, restore the latest encrypted copy, re-attach secrets, re-register the webhook, publish the newest workflow, test.

## Versioning

- Each workflow version is a separate exported file with a dated changelog entry.
- Superseded versions are kept so the history of the design is visible.
- This repository's history was rebuilt from saved exports because the real work happened before version control. See the README.

## Access

- Server administration only from the owner's devices over the private mesh.
- Accounts for the stack are opened in the owner's own name, never in a company's or partner's. If a company is ever sold or a partner joins, the stack stays with the owner.
- Each company using the stack is meant to get its own data and logins.

## Housekeeping rhythm

| Cadence | Task |
|---|---|
| Nightly | Backup and off-site copy |
| Weekly | Security check and assistant audit |
| Quarterly | Restore test |
| Per change | Export, scrub, commit, changelog |
