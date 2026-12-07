# Changelog

One entry per saved workflow export, newest first. Dates come from the build notes and test logs; see the README for how this history was reconstructed.

## 2026-12-06 - Tighten docs for a skeptical read

- Added a "How to evaluate this repo" section to the README: what a reader can check in the JSON (node counts, connections, changelog) and what cannot be verified from this tree (production status, test scripts, backups, specialist assistants, any time or money figures).
- Cut or qualified claims that were broader than the exports: third-party services are named as such; email ingest is not in this repo; the daily profit-and-loss report is outside these workflows; test pass counts are pointed at [testing](docs/testing.md) as unreproducible from the public copy.
- Named the **Ask AI** node in the workflow guides (it is the X-topics model call). Explained redactions in plain terms: prompts and keyword lists were removed to protect the business; structure is intact.
- Clarified the reconstructed history, including that two later commits are empty in this rewritten history because redaction was applied from the first export onward.


## 2026-12-06 - Documentation set and competitor-safe redaction

- Added a docs folder: architecture with a full-stack diagram, how routing works, a guide to every workflow export, security and privacy, backup approach, operations runbook, testing, design decisions, a case study, the dedicated agent server (in progress) and a roadmap.
- Added a `.env.example` with placeholder names only, and an MIT license.
- Rewrote the README opening in plain business terms and added a documentation index and status table.
- Redacted system prompts, keyword and routing tables, and owner-mapping tables in all six workflow exports, replacing them with short `REDACTED` notes. Structure, node names and node connections are unchanged, and every Code node still passes a syntax check.
- Neutralized vendor wording in the public copy: the X-topics model node is named `Ask AI`, the forced prefix is `@ai`, and password-manager references no longer name a product.
- No new workflow export was added in this entry. The live n8n canvas could not be exported from the build environment; a versioned export of the current graph is on the roadmap.

## 2026-11-30 - Voice notes and receipt-year fix (whatsapp-inbound-v4)

- New voice branch: get the audio, download it, send it to Gemini for a transcript, then run the transcript through exactly the same routing as a typed message.
- Replies to voice notes start with "I heard: ..." (Spanish and English), so a bad transcript is obvious. Transcripts are never written to the Inbox or any file.
- If a voice note cannot be read, the reply says to try again or type it, with a short reason to help debugging.
- Receipt dates: Gemini is now told today's date. A date more than about 400 days old, or in the future, is corrected to the current year and the row notes say "year corrected".
- 49 offline checks passed, including every year-correction case and the rule that voice and typed text take the same route.

## 2026-11-29 - The Inbox design (whatsapp-inbound-v3)

- Redesign: instead of a receipts log, every photo or PDF becomes one row in a shared Inbox sheet, with the specialist bot that owns it. Each bot reads its own rows on its own schedule and keeps its own sheet. n8n never writes to the bots' sheets.
- Gemini now sorts documents into types (receipt, statement, job photo, property photo, equipment label, insurance paper, legal paper, tax form, resale item, idea, benefits letter, other) and the type plus the company decides the owner bot.
- Files are saved only for the bots that need them, or when the caption says "guardar" or "save" ("no guardar" always wins). Tax forms are never kept.
- Videos are saved only when the caption says "guardar".
- Health papers stop before anything is downloaded or stored. The reply points the owner to the health bot in the app.
- Duplicate protection: a fingerprint of vendor, date, total and last four digits, plus the WhatsApp message id and file hash.
- Successful runs are no longer kept in n8n's history, for privacy. Failed runs are kept.
- Tested locally against mocks of the Meta and model services: 31 of 31 checks passed.

## 2026-11-29 - First media step: receipt photos (whatsapp-inbound-v3-receipts-only)

- Adds a "Message kind" step that sorts each message into text, receipt photo or PDF, a swipe-reply correction, or other.
- A receipt photo or PDF is read by Gemini (never the cheapest model), saved to Drive and logged to a receipts sheet through an Apps Script web app. The owner gets a short confirmation.
- Only the last four digits of a card are kept. Any run of 12 or more digits is replaced by `[removed]`.
- Swipe-replying to a confirmation with a company word fixes the company in the log.
- Voice notes and videos get a polite "not yet".
- Superseded the same night by the Inbox design (v3).

## 2026-11-29 - Text replies on WhatsApp (whatsapp-inbound-v2)

- Connects the `routing-v1` rules to the WhatsApp flow. A text message is routed to Gemini, the X-topics model or DeepSeek, and the answer is sent back on WhatsApp.
- Marks the incoming message as read.
- Any message that is not text gets a short bilingual "text only for now" reply.
- No retries and no loops: if sending fails, the run fails and shows in n8n's executions.

## 2026-11-29 - WhatsApp front door, receive only (whatsapp-inbound-v1)

- Adds the WhatsApp Cloud API webhook: answers Meta's one-time verification request and receives messages.
- Checks the HMAC signature on every incoming message, written in plain JavaScript so it needs no extra n8n settings. It fails closed: until the signing value is set, every message is dropped.
- Ignores delivery and read receipts, and keeps only messages from the owner's own number.
- Sends nothing back. Every run is visible in n8n's execution list, which acts as the log.

## 2026-11-26 - Chat-only routing (routing-v1)

- First MASTER ALFRED workflow: a chat trigger, a "Decide route" code node, a switch, three model calls and a "Format reply" node.
- Six ordered rules: (1) confidential topics (money, cards, banks, taxes, passwords and codes, health, identity, crypto, in English and Spanish) always go to Gemini, even if another model was requested; (2) an `@gemini`, `@ai` or `@deepseek` prefix forces that model; (3) X topics go to the X-topics model; (4) Google, calendar, voice and text-message topics go to Gemini; (5) Facebook, Instagram and Meta topics get "not connected yet" and no model; (6) everything else goes to DeepSeek as the cheap default.
- All model calls go through one internal LiteLLM gateway using model aliases. No fallback: if a model fails, the reply says so.
- Every reply ends with a short tag naming the model and the reason for the route.
- Tested offline against 31 example messages; all passed.
