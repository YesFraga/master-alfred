# Roadmap

What is done, what is in progress and what is only planned. Nothing in "planned" is promised for a date.

## Done

- Chat-only model routing with sensitive-topic protection (routing v1)
- WhatsApp front door with signature checks and owner-only access (inbound v1)
- Text questions answered on WhatsApp (inbound v2)
- Inbox design for photos and PDFs with owner assistants, health-paper stop, duplicate protection (inbound v3)
- Voice notes and a receipt-year check (inbound v4), live on WhatsApp from 2026-12-01 according to the build notes
- Nightly local backup and an encrypted off-site copy, with one restore test passed
- Architecture, security, backup, operations, testing and design documentation

## In progress

- **Dedicated agent server evaluation.** Isolated and being assessed; see [the agent server](dedicated-agent-server.md).
- **Syncing this repository with the live n8n canvas.** The live canvas can include changes made after the last export in this repository. An export of the current graph is planned as a new versioned file.

## Planned

- **Quarterly restore tests,** with the first due around late February 2027.
- **A fallback model from a second provider** for provider outages, with the sensitive-topic rule still enforced.
- **Per-model spend caps** on the model gateway.
- **Automated alerts** when a workflow run fails.
- **A repeatable test harness** that runs the checks in [testing](testing.md) on every change.
- **Video understanding** beyond saving a clip on request.
- **Longer caption instructions** acted on, with the owner's approval. Today they are logged for the assistant that owns the item.
- **A hand-off between the agent server and the specialist assistants,** if the evaluation justifies it.
- **A reusable template** so the same pattern can be set up for another small service business. Nothing is offered to outside clients yet.
