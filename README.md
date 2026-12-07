# MASTER ALFRED

**A private AI back office for a small service business, run from one WhatsApp number.**

Message it a photo of a receipt, a voice note or a question. The workflows in this repository sort the message, file a row in ordinary spreadsheets, and send a reply. A person can open the sheet, see what happened, and take over.

The workflows run on a server the owner controls. WhatsApp delivery, the model providers and Google Sheets are still third-party services. Models are called through a gateway by alias, so a model can be swapped without rewriting the workflows.

MASTER ALFRED was built by Gerardo Fraga (YesFraga) to run his own company, Junk GOGO, a junk removal business in Miami. This repository holds sanitized exports of its n8n workflows and the documentation behind them. Read the [case study](docs/case-study-junk-gogo.md) for how it is used in practice.

## What it does for a small service business

| For the owner | How |
|---|---|
| **A photo becomes a filed row** | A receipt, job photo, equipment label or insurance paper is classified and logged as one Inbox row. |
| **Messages are sorted by rule** | Questions go to one of three models, chosen by an ordered rule list (see [how routing works](docs/how-routing-works.md)). Papers are assigned to a specialist assistant by document type. |
| **Receipts filed, with a duplicate fingerprint** | Vendor, date and total are extracted. The workflow writes a fingerprint (vendor, date, total, last four card digits, plus the WhatsApp message id and file hash) so the same receipt is not logged twice. This repository only shows the WhatsApp path; there is no email-ingest workflow here. |
| **Works by voice, in English or Spanish** | A voice note is transcribed and handled like typed text. The reply starts with what the system heard, so mistakes are visible. |
| **A daily money summary (not in this repo)** | At the owner's company, other assistants build a daily profit-and-loss report from logged jobs and costs. That work is not in these n8n exports and cannot be verified from this repository. |
| **Privacy by default** | Only the owner's number is accepted. Card numbers are cut to four digits. Health papers are never stored. Sensitive questions never go to the cheapest model. |
| **Backups that leave the building** | Nightly local backups plus an encrypted off-site copy, as described in [backups](docs/backups.md). A restore test is recorded in the build notes; it cannot be re-run from this repository. |
| **Built to be replaceable** | Records live in ordinary spreadsheets. Models are called by alias. The node graph is readable; the exact prompts and keyword lists are not published (see below). |

## How it fits together

```mermaid
flowchart LR
    Phone["Owner's phone<br/>(WhatsApp)"] -->|text, voice, photo, PDF| Meta["Meta WhatsApp<br/>Cloud API"]
    Meta -->|signed webhook| N8N

    subgraph Server["Self-hosted server"]
        N8N["n8n workflows<br/>signature check, owner only,<br/>sort, route or read"]
        LLM["Model gateway<br/>one place to swap models"]
        N8N --> LLM
    end

    LLM --> Gemini["Gemini<br/>sensitive topics, voice, vision"]
    LLM --> Xmodel["Model for X topics"]
    LLM --> DeepSeek["DeepSeek<br/>everyday default"]

    N8N -->|one row per item| Sheets[("Google Sheets Inbox<br/>and Drive")]
    Sheets --> Bots["Specialist assistants<br/>each reads its own rows"]
    N8N -->|reply| Meta
    Server -.->|encrypted copies| Backups[("Off-site backups")]
```

The full diagram and an end-to-end walkthrough are in [docs/architecture.md](docs/architecture.md).

## Documentation

| Read this | To learn |
|---|---|
| [Architecture](docs/architecture.md) | The whole stack, with a diagram, and one message end to end |
| [How routing works](docs/how-routing-works.md) | How the right AI is chosen, and why sensitive topics win |
| [Workflow guide](docs/workflows/README.md) | Every exported workflow, node group by node group |
| [Security and privacy](docs/security-and-privacy.md) | What protects it, and the honest gaps |
| [Backup approach](docs/backups.md) | What is backed up, what was verified, what is still ahead |
| [Operations runbook](docs/operations-runbook.md) | Monitoring, changing, recovering and versioning |
| [Testing](docs/testing.md) | How each version was tested and what the tests cannot prove |
| [Design decisions](docs/design-decisions.md) | Why it is built this way, and what went wrong along the way |
| [Case study](docs/case-study-junk-gogo.md) | How it runs at a junk removal company |
| [Dedicated agent server](docs/dedicated-agent-server.md) | An isolated server evaluating an open-source agent (in progress) |
| [Roadmap](docs/roadmap.md) | Done, in progress and planned |
| [`.env.example`](.env.example) | The settings the stack expects, names only |

> **About this repository.** These are sanitized exports of real n8n workflows, not a runnable install. Secrets, addresses, IDs, webhook paths and credential names are placeholders (`<WEBHOOK_PATH>`, `<PHONE_NUMBER_ID>`, `<CREDENTIAL_WHATSAPP>` and similar). The system prompts and the tuned keyword and routing tables were removed to protect the business; you will see short `REDACTED` notes in their place. The node graph, node names, connections and the shape of the logic are intact, so the design can still be judged. The files will not run until the placeholders are filled and the redacted pieces are supplied.
>
> **About the history.** This repository was published in one batch on 2026-12-06. The real work was done earlier without version control. The first six commits are the saved workflow exports, in the order they were built. Commit dates come from the version dates in the build notes and test logs, not from file timestamps. Where the notes give only a day, the time of day is a nominal placeholder (for example noon). The remaining commits, made the same day the repo was assembled, are documentation, the redaction pass, and wording cleanup. Two of those commits are empty in this rewritten history, because redaction was applied from the first export onward. That is intentional, not evidence of later work.

## How to evaluate this repo

This is a public, sanitized snapshot of one owner's self-hosted WhatsApp assistant, not a product pitch with client results. If you paste it into another AI or review it yourself, these are the checks that hold up and the ones that do not.

**What you can verify here, without trusting the prose**

- All six files in `workflows/` are valid JSON. Node counts: routing v1 **8**, inbound v1 **12**, v2 **22**, v3 receipts-only **37**, v3 **39**, v4 **49**. Every connection points at a node that exists. The only unconnected node in each file is the "Read me" sticky note.
- [CHANGELOG.md](CHANGELOG.md) has one dated entry per export, plus later documentation entries. The [version table](#versions) and [docs/workflows](docs/workflows/README.md) name the same files and the same node groups.
- Open a workflow in n8n or read the JSON: signature check, owner-only filter, the "Decide route" switch, the Inbox row, the health-paper stop, and the v4 voice branch are all there as nodes, not just as documentation.
- Redaction is explicit: search the JSON for `REDACTED` and for placeholders such as `<WEBHOOK_PATH>`. Structure is present; prompts and keyword lists are not.

**What you cannot verify from this repository alone**

- That the system is running in production right now, or what the live n8n canvas looks like (the notes say v4 went live on 2026-12-01; a later export is not in this repo yet).
- The quoted test counts (31 routing cases, 31 Inbox cases, 49 v4 checks). Those are taken from internal test logs. The test scripts and fixtures are not published, so the numbers cannot be re-run from here. See [testing](docs/testing.md).
- Backups, the one recorded restore test, or the dedicated agent server. Those are described from internal notes; they are not in this tree.
- The specialist assistants, the daily profit-and-loss report, or any email ingest. They are not part of these exports.
- How well the models actually classify receipts or transcribe voice. The workflow handles their answers; it does not prove model quality.
- Time saved or money earned. No such figures are published, because none were measured in a way that would stand up.

The git history looking "all at once" is expected: it was rebuilt and published on 2026-12-06 from earlier saved exports, and this README says so.

## What it does, in detail

- **Receives WhatsApp messages** through the Meta WhatsApp Cloud API. Every incoming request has its signature checked and anything that fails is dropped. Only the owner's own number is accepted.
- **Routes questions to the right AI.** Plain, readable rules decide between three models. Sensitive topics (money, health, identity, passwords, crypto, in English and Spanish) always go to Gemini and never to the cheapest model. Nothing falls back silently: if a model fails, the reply says so.
- **Understands voice notes.** Gemini transcribes the audio, then the text takes exactly the same path as a typed message.
- **Reads photos and PDFs.** Each is classified, vendor, date and total are extracted, and one row goes to a shared Inbox sheet naming the specialist assistant that owns it.
- **Keeps almost nothing it does not need.** Files are kept only where an assistant needs them or when the caption says "guardar" or "save".
- **Writes a duplicate fingerprint** from vendor, date, total and last four digits (plus the WhatsApp message id and file hash). This repo only includes the WhatsApp ingest path.
- **Lets the owner fix mistakes from the phone** by swipe-replying to a confirmation.

## Status

| Part | Status |
|---|---|
| Routing, WhatsApp text, photos, PDFs, voice | The latest export in this repo is v4 (49 nodes). Internal notes say it was published on the owner's number from 2026-12-01. The live canvas may have changed since; a fresh export is on the roadmap. |
| Backups with an encrypted off-site copy | Described in [backups](docs/backups.md). One restore test is recorded in the build notes (2026-11-23). That test cannot be re-run from this repository. |
| Dedicated agent server | In progress, an isolated evaluation |
| Syncing this repository with the live n8n canvas | In progress |
| Offering this to other businesses | Not yet. See the [roadmap](docs/roadmap.md) |

## Versions

The repository holds six exports, oldest first. Details are in [CHANGELOG.md](CHANGELOG.md).

| File | What changed |
|---|---|
| `workflows/routing-v1.json` | **Chat-only routing.** A chat trigger, a "Decide route" code node holding the six ordered rules, a switch, three model calls through the gateway, and a "Format reply" node that adds a short tag saying which AI answered and why. No actions, no WhatsApp yet. Offline routing checks are described in [testing](docs/testing.md); the scripts are not in this repo. |
| `workflows/whatsapp-inbound-v1.json` | **Receive only.** Adds the WhatsApp front door: answers Meta's verification request, checks the signature of every message (and fails closed if the signing value is not set), ignores delivery receipts, and keeps only messages from the owner's number. It sends nothing back. |
| `workflows/whatsapp-inbound-v2.json` | **Text replies.** Plugs the routing rules from `routing-v1` into the WhatsApp flow. A text message is routed to one of three models and the answer comes back on WhatsApp. Other message types get a polite "text only for now". |
| `workflows/whatsapp-inbound-v3-receipts-only.json` | **First media step: receipts.** Adds a "Message kind" step and a receipt branch. A photo or PDF is read by Gemini, saved to Drive and logged to a receipts sheet. Card numbers are cut to the last four digits. A swipe-reply fixes the company. This was replaced the same night by the redesign below. |
| `workflows/whatsapp-inbound-v3.json` | **The Inbox design.** Instead of one receipts log, every photo or PDF becomes one row in a shared Inbox sheet with an owner bot attached. It adds document types beyond receipts, short video saving, a health-paper stop before anything is downloaded, duplicate fingerprints, and a rule that successful runs are not kept in n8n's history. Local tests are described in [testing](docs/testing.md); the scripts are not in this repo. |
| `workflows/whatsapp-inbound-v4.json` | **Voice notes and a date fix.** Adds a voice branch: download, transcribe with Gemini, then the normal text path, with an "I heard" line at the top of the reply. Transcripts are never logged. It also hands Gemini today's date and corrects receipt years that are more than about a year old or in the future. Offline checks are described in [testing](docs/testing.md); the scripts are not in this repo. |

## Design principles

1. **AI is a helper on top of plain sheets a human can edit.** The record is a spreadsheet, not a model's memory. If every AI is switched off, the sheets are still there and a person can carry on.
2. **Secrets live in a password manager, never in workflows or chats.** Exports contain only placeholders. Credentials are attached inside n8n, not inside the JSON.
3. **Nothing is sent without the owner's approval.** The assistant answers the owner and logs data. It does not message third parties, spend money or open accounts on its own.
4. **Sensitive things get the careful path.** Confidential topics never go to the cheapest model. Health papers are never stored. Card numbers are cut to four digits.
5. **Fail loudly, never silently.** There is no automatic fallback to another model. A failure is reported in the reply and in n8n's history, and failed runs are kept for debugging.
6. **Be reversible.** The later versions each carry an "undo" note: unpublish the new one, publish the previous one.
7. **No vendor lock-in.** The model gateway and the sheet-based records mean any single AI or tool can be replaced.

## Reading the workflows

- Import any file into n8n to inspect the node graph. Open the "Read me" sticky note on each canvas for the version's own notes. Each version also has a page in [docs/workflows](docs/workflows/README.md).
- Placeholders you will see: `<WEBHOOK_PATH>`, `<PHONE_NUMBER_ID>`, `<LLM_GATEWAY>`, `<CREDENTIAL_...>`, `<CARD_LAST4_HINTS>`, `PASTE_...` values for the owner's number, the verification value, the signing value and the Apps Script URL, and `REDACTED` notes where model instructions and tuned lookup tables were removed.
- Company and property names inside the routing tables are generic stand-ins (for example "Property A"). The real mapping is removed from this public copy.
- `pinData` and `staticData` are emptied in every export, so no sample payloads or stored state are included.

## Author

Gerardo Fraga (YesFraga) is the founder of Junk GOGO and of FORZA GOGO, an early-stage brand for bringing this kind of system to other small service businesses. FORZA GOGO has no client deployments yet, and nothing in this repository is a claim otherwise.

## License

[MIT](LICENSE)
