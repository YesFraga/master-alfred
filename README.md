# MASTER ALFRED

MASTER ALFRED is a self-hosted assistant hub that Gerardo Fraga (YesFraga) built for himself and his small businesses. He started building it with several AI models.

In plain English: it is one WhatsApp number that he can message from his phone. He can send it a text, a voice note, or a photo of a receipt, and the hub works out what it is and who should handle it. Questions go to the AI model best suited to answer them. Receipts, job photos and other papers go to a specialist bot that owns that kind of work. Everything is written down in ordinary Google Sheets and Drive folders, so a person can always open the sheet, see what happened, and take over.

It runs on a server he controls. Nobody else's platform sits in the middle, and any AI model can be swapped for another without rebuilding the workflows.

> **About this repository.** The workflows here are sanitized exports of the real ones. Every address, ID, phone number, webhook path, credential name, and business-sensitive detail has been replaced with a placeholder such as `<WEBHOOK_PATH>`, `<PHONE_NUMBER_ID>` or `<CREDENTIAL_WHATSAPP>`. Node structure, node names, routing logic and prompts are kept so the design can be read and judged. They will not run until the placeholders are filled in.
>
> **About the history.** The git history was reconstructed from the saved workflow exports on 2026-12-06. The real work happened without version control. Each commit is one saved export, in order. Commit dates come from the version dates written in the build notes and test logs, not from file timestamps. Where the notes give only a day, the time of day is a nominal placeholder. The final commit is the day this repository was assembled.

## What it does

- **Receives WhatsApp messages** through the Meta WhatsApp Cloud API. Every incoming request has its signature checked, and anything that fails is dropped. Only the owner's own number is accepted.
- **Routes questions to the right AI.** A set of plain, readable rules decides between Gemini, the X-topics model and DeepSeek. Sensitive topics (money, health, identity, passwords, crypto, in English and Spanish) always go to Gemini and never to the cheapest model. Everyday questions go to the cheap default. Nothing falls back silently: if a model fails, the reply says so.
- **Understands voice notes.** Gemini transcribes the audio, then the text goes down exactly the same path as a typed message. The reply starts with what it heard, so mistakes are visible.
- **Reads photos and PDFs.** Gemini classifies each one (receipt, job photo, equipment label, insurance paper, and so on), pulls out the vendor, date and total, and logs one row to a shared Inbox sheet. Each row names the specialist bot that owns it.
- **Keeps almost nothing it does not need.** Card numbers are cut to the last four digits. Health papers are never downloaded or stored. Files are kept only where a bot actually needs them, or when the owner writes "guardar" or "save" in the caption.
- **Catches duplicates.** A receipt that arrives twice, from WhatsApp and from email for example, is recognised from a fingerprint of vendor, date, total and last four digits.
- **Lets him fix mistakes from the phone.** Swipe-reply to a confirmation with a company or bot word and the row is corrected.

## Architecture

```mermaid
flowchart LR
    Phone["Owner's phone<br/>(WhatsApp)"] -->|text, voice, photo, PDF| Meta["Meta WhatsApp<br/>Cloud API"]
    Meta -->|signed webhook| N8N

    subgraph Server["Self-hosted cloud server (private VPN mesh for admin access)"]
        N8N["n8n workflows<br/>verify signature, owner only"]
        LLM["LiteLLM gateway<br/>one place to swap models"]
        N8N --> LLM
    end

    LLM --> Gemini["Gemini<br/>sensitive topics, voice, vision"]
    LLM --> Xmodel["Model for X topics"]
    LLM --> DeepSeek["DeepSeek<br/>everyday default"]

    N8N -->|one row per item| Sheets[("Google Sheets Inbox<br/>+ Drive folders<br/>via Apps Script")]
    Sheets --> Bots["Specialist bots<br/>(LEDGER, JUNKIE, KASA, SHIELD, ...)"]
    N8N -->|reply| Meta
    Server -.->|encrypted copies| Backups[("Off-site<br/>encrypted backups")]
```

**The stack, in generic terms**

| Layer | What it is |
|---|---|
| Server | A rented cloud server running Docker, with a firewall, key-only logins, and no public admin door. Admin access goes through a private VPN mesh between the owner's own devices. |
| Workflows | n8n, self-hosted. Each version in this repo is one exported workflow. |
| Model gateway | LiteLLM. n8n talks to one internal address and asks for a model by alias. Swapping a model is a gateway setting, not a workflow change. |
| Models | Gemini, the X-topics model and DeepSeek. |
| Front door | Meta WhatsApp Cloud API, using a signed webhook. |
| Records | Google Sheets for the Inbox and each bot's own sheets, Google Drive for kept files, and a small Apps Script web app that n8n calls to write rows and files. |
| Backups | The host's own server backups, plus encrypted off-site copies of the database and files (being finished). |

## Versions

The repository holds six exports, oldest first. Details are in [CHANGELOG.md](CHANGELOG.md).

| File | What changed |
|---|---|
| `workflows/routing-v1.json` | **Chat-only routing.** A chat trigger, a "Decide route" code node holding the six ordered rules, a switch, three model calls through the gateway, and a "Format reply" node that adds a short tag saying which AI answered and why. No actions, no WhatsApp yet. The 31 offline routing tests all passed. |
| `workflows/whatsapp-inbound-v1.json` | **Receive only.** Adds the WhatsApp front door: answers Meta's verification request, checks the signature of every message (and fails closed if the signing value is not set), ignores delivery receipts, and keeps only messages from the owner's number. It sends nothing back. |
| `workflows/whatsapp-inbound-v2.json` | **Text replies.** Plugs the routing rules from `routing-v1` into the WhatsApp flow. A text message is routed to Gemini, the X-topics model or DeepSeek and the answer comes back on WhatsApp. Other message types get a polite "text only for now". |
| `workflows/whatsapp-inbound-v3-receipts-only.json` | **First media step: receipts.** Adds a "Message kind" step and a receipt branch. A photo or PDF is read by Gemini, saved to Drive and logged to a receipts sheet. Card numbers are cut to the last four digits. A swipe-reply fixes the company. This was replaced the same night by the redesign below. |
| `workflows/whatsapp-inbound-v3.json` | **The Inbox design.** Instead of one receipts log, every photo or PDF becomes one row in a shared Inbox sheet with an owner bot attached. It adds document types beyond receipts, short video saving, a health-paper stop before anything is downloaded, duplicate fingerprints, and a rule that successful runs are not kept in n8n's history. 31 of 31 local tests passed. |
| `workflows/whatsapp-inbound-v4.json` | **Voice notes and a date fix.** Adds a voice branch: download, transcribe with Gemini, then the normal text path, with an "I heard" line at the top of the reply. Transcripts are never logged. It also hands Gemini today's date and corrects receipt years that are more than about a year old or in the future. 49 offline checks passed. |

## Design principles

1. **AI is a helper on top of plain sheets a human can edit.** The record is a spreadsheet, not a model's memory. If every AI is switched off, the sheets are still there and a person can carry on.
2. **Secrets live in a password manager, never in workflows or chats.** Exports contain only placeholders. Credentials are attached inside n8n, not inside the JSON.
3. **Nothing is sent without the owner's approval.** The assistant answers the owner and logs data. It does not message third parties, spend money or open accounts on its own.
4. **Sensitive things get the careful path.** Confidential topics never go to the cheapest model. Health papers are never stored. Card numbers are cut to four digits.
5. **Fail loudly, never silently.** There is no automatic fallback to another model. A failure is reported in the reply and in n8n's history, and failed runs are kept for debugging.
6. **Be reversible.** The later versions each carry an "undo" note: unpublish the new one, publish the previous one.
7. **No vendor lock-in.** The model gateway and the sheet-based records mean any single AI or tool can be replaced.

## Reading the workflows

- Import any file into n8n to inspect the node graph. Open the "Read me" sticky note on each canvas for the version's own notes.
- Placeholders you will see: `<WEBHOOK_PATH>`, `<PHONE_NUMBER_ID>`, `<LLM_GATEWAY>`, `<CREDENTIAL_...>`, `<CARD_LAST4_HINTS>`, `PASTE_...` values for the owner's number, the verification value, the signing value and the Apps Script URL.
- Company and property names inside the routing tables are generic stand-ins (for example "Property A"). The real mapping is removed from this public copy.
- `pinData` and `staticData` are emptied in every export, so no sample payloads or stored state are included.

## Author

YesFraga
