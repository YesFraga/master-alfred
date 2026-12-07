# Security and privacy

This page describes how MASTER ALFRED is protected and how it limits what it knows. It lists what is in place, then what is still open. It is a description of practice, not a certification.

## Principles

1. **Only the owner can command it.** The workflows accept one sender, the owner's own WhatsApp number.
2. **Authenticate before anything else.** Every incoming request is signature-checked before any other step runs. A failed check drops the request.
3. **Secrets live in a password manager.** Never in a workflow export, a chat, a document or a screenshot.
4. **Know as little as possible.** Keep a data row, not the photo. Keep four digits of a card, not sixteen. Do not keep health papers at all.
5. **Nothing is sent to third parties without the owner.** The system answers the owner and logs data. It does not message customers, spend money or open accounts.
6. **Sensitive questions take the careful path.** They are routed to a stronger model first and are never sent to the cheapest one, even as a fallback.

## In place

### Access and network

- A rented cloud server running Docker, with a firewall in front of it and key-only logins. Password logins are off.
- No public admin door. Administration happens only from the owner's own devices over a private VPN mesh.
- The database listens on the server itself only.
- A public HTTPS endpoint exists so Meta can deliver WhatsApp messages. Every request to it must carry a valid signature.

### Message handling

- **Signature check, fails closed.** The signature of each request body is recomputed and compared. If the signing value is missing, everything is dropped rather than accepted.
- **Owner-only filter.** Messages from any other number are discarded.
- **Read receipts and delivery notices are ignored,** which keeps logs free of noise.
- **No automatic retries or loops** on sending, so a fault cannot spam the owner.

### Data minimisation

- Card numbers are cut to the last four digits. Any run of twelve or more digits in extracted text is replaced with `[removed]`.
- Health papers stop before anything is downloaded or stored. A health caption stops the flow even before the file is fetched.
- Voice-note transcripts are never written to a sheet or a file. They are used once, to answer.
- Tax forms are never kept by this system.
- Files are saved only when an assistant needs them or when the owner's caption says to save. "Do not save" always wins.
- Successful workflow runs are not kept in n8n's history from v3 on. Failed runs are kept for debugging.

### Secrets

- Credentials are attached inside n8n and are not part of the exports. Exports in this repository contain placeholders only.
- The model gateway holds the provider keys, so workflows never carry them.
- If a key is ever exposed, it is replaced with a new random key, the gateway is recreated, the n8n credential is updated and the new key goes into the password manager. This was done once, the same day, when a gateway key was pasted into a chat.

### AI-specific protections

- Model output is treated as data, never as an instruction. A message or document cannot make the workflow take new actions, because the workflows have no action steps beyond reply and log.
- Prompts for vision and transcription require structured output, and the parsing step discards anything that does not fit.
- No fallback to a different model on failure. The owner is told.

## Honest gaps and work in progress

| Area | Status |
|---|---|
| Per-model spend caps on the gateway | Planned |
| A hardened reverse proxy in front of the public endpoint | Planned, only if a second public endpoint is needed |
| Prompt-injection test of the dedicated agent server | Scheduled as part of its evaluation; results are not published here. See [the agent server](dedicated-agent-server.md) |
| Automated alerting when a workflow run fails | Planned. Today failures appear in the reply and in n8n's execution list |
| Fallback model from a second provider | Planned, with the sensitive-topic rule still enforced |
| Formal outside security review | Not done |

## Related

[Backups](backups.md) · [Operations runbook](operations-runbook.md) · [How routing works](how-routing-works.md)
