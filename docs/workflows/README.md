# Workflow guide

Each exported workflow in [`../../workflows/`](../../workflows/) has its own page here, oldest first. Every page lists what the version adds, its node groups in the order data flows through them, what it deliberately does not do, and how to undo it.

| Version | Page | In one line |
|---|---|---|
| routing v1 | [routing-v1.md](routing-v1.md) | Chat-only: pick a model by rule and answer |
| inbound v1 | [whatsapp-inbound-v1.md](whatsapp-inbound-v1.md) | WhatsApp front door, receive and log only |
| inbound v2 | [whatsapp-inbound-v2.md](whatsapp-inbound-v2.md) | Text questions answered on WhatsApp |
| inbound v3 (receipts only) | [whatsapp-inbound-v3-receipts-only.md](whatsapp-inbound-v3-receipts-only.md) | First media step; replaced the same night |
| inbound v3 | [whatsapp-inbound-v3.md](whatsapp-inbound-v3.md) | Inbox design: one row per item with an owner |
| inbound v4 | [whatsapp-inbound-v4.md](whatsapp-inbound-v4.md) | Voice notes and a receipt-year safety check |

Notes that apply to all of them:

- Placeholders such as `<WEBHOOK_PATH>` and `PASTE_...` must be filled before a workflow can run. Credentials are attached inside n8n.
- Code-node prompts and keyword tables are replaced with short redaction notes in this public copy.
- Every workflow contains a "Read me" sticky note with the version's own notes.
- Failed runs are kept in n8n's execution list. From v3 on, successful runs are not kept, for privacy.
