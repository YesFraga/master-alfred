# Architecture

MASTER ALFRED is a small, self-hosted system with one front door (a private WhatsApp number), one workflow engine, one model gateway and plain spreadsheets as the system of record. This page shows the whole stack and walks through a message from end to end.

## The whole stack

```mermaid
flowchart TB
    subgraph Owner["Owner"]
        Phone["Phone: WhatsApp<br/>text, voice note, photo, PDF"]
        Admin["Owner's own devices<br/>(admin access)"]
    end

    Phone --> Meta["Meta WhatsApp Cloud API"]
    Meta -->|"signed webhook"| Edge

    subgraph Server["Self-hosted cloud server: Docker, firewall, key-only logins"]
        Edge["Single HTTPS entry point<br/>(webhook path only)"]
        N8N["n8n workflows<br/>1 check signature<br/>2 owner only<br/>3 sort message kind<br/>4 route or read"]
        PG[("Postgres<br/>n8n data, local only")]
        LLM["Model gateway (LiteLLM)<br/>aliases, no keys in workflows"]
        Edge --> N8N
        N8N --- PG
        N8N --> LLM
    end

    Admin -.->|"private VPN mesh<br/>no public admin door"| Server

    LLM --> Gemini["Gemini<br/>sensitive topics, voice, vision"]
    LLM --> Xmodel["Model for X topics"]
    LLM --> DeepSeek["DeepSeek<br/>everyday default"]

    N8N -->|"one row per item"| Script["Apps Script web app<br/>shared-secret check"]
    Script --> Inbox[("Google Sheets Inbox")]
    Script --> Drive[("Google Drive folders<br/>only when a file must be kept")]
    Inbox --> Bots["Specialist AI assistants<br/>each reads only its own rows<br/>(money, operations, property, insurance, taxes ...)"]
    Bots --> Sheets[("Each assistant's own sheets")]
    N8N -->|"reply"| Meta

    Server -.->|"nightly, encrypted before upload"| Offsite[("Off-site encrypted backups")]

    Agent["Dedicated agent server<br/>(evaluation)"] -.-|"separate, private network<br/>not wired into n8n yet"| Admin
```

Solid lines are in use today. Dotted lines are access paths (admin, backups) or things that are separate or still in progress.

## What each part does

| Part | Role | Notes |
|---|---|---|
| WhatsApp number | The only front door for commands | Meta's official Cloud API, not an unofficial bridge. Only the owner's own number is accepted. |
| n8n | Runs the workflows | Self-hosted. Every version in this repository is one exported workflow. |
| Model gateway | One address for all AI models | n8n asks for a model by alias. Changing a model is a gateway setting, not a workflow rewrite. |
| Models | Gemini, DeepSeek and a third model for X topics | Chosen per message by readable rules; see [how routing works](how-routing-works.md). |
| Apps Script web app | Writes rows and files to Google Sheets and Drive | Protected by a shared secret. n8n never writes to the specialist assistants' own sheets. |
| Google Sheets and Drive | The system of record | Ordinary files a person can open and edit. |
| Specialist assistants | One assistant per area (money, operations, property, insurance, taxes and so on) | Each reads only the Inbox rows addressed to it. |
| Postgres | n8n's own database | Listens on the server itself only. |
| Backups | Nightly local copy plus an encrypted off-site copy | See [backups](backups.md). |
| Dedicated agent server | An open-source agent evaluated on its own machine | See [the agent server](dedicated-agent-server.md). In progress. |

## One message, end to end

1. **Receive.** Meta posts the message to the webhook. The workflow answers Meta's one-time verification request, and for every real message it checks the signature first. A bad or missing signature is dropped and nothing else runs.
2. **Owner only.** Delivery receipts are ignored and any sender other than the owner's number is discarded.
3. **Mark as read.** A read receipt goes back so the owner sees the message arrived.
4. **Sort the kind.** The "Message kind" step decides: typed text, voice note, photo or PDF, video, a swipe-reply fix to an earlier confirmation, or something unsupported.
5. **Handle it.**
   - *Text* goes through the routing rules to one model and the answer comes back on WhatsApp with a short tag saying which model answered and why.
   - *Voice* is transcribed by Gemini, then follows the text path. The reply starts with what was heard.
   - *Photo or PDF* is read by Gemini, classified, and written as one Inbox row with an owner assistant. Health papers stop before anything is downloaded.
   - *Fix* replies correct the company or owner on an existing row.
6. **Reply.** A short confirmation goes back on WhatsApp. Failures are reported in the reply and kept in n8n's execution list.

Each stage is documented per version in [workflows/](workflows/).

## Design boundaries

- **n8n does plumbing, not decisions about money.** It reads, sorts and logs. The specialist assistants own the sheets and the follow-up work.
- **No third-party actions.** The workflows answer the owner and log data. They do not message customers, spend money or open accounts.
- **No hidden state.** If the AI is switched off, the sheets are still complete and a person can carry on.
