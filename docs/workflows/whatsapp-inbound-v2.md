# inbound v2: text replies

**File:** [`workflows/whatsapp-inbound-v2.json`](../../workflows/whatsapp-inbound-v2.json) · **Nodes:** 22 · **Date:** 2026-11-29

## What it adds

Plugs the [routing rules](../how-routing-works.md) into the WhatsApp flow. A typed question is routed, answered by the chosen model and sent back on WhatsApp.

## Node groups

| Group | Nodes | What happens |
|---|---|---|
| Front door | Verify and receive nodes, Check signature, Only owner | Unchanged from [v1](whatsapp-inbound-v1.md). |
| Read receipt | Mark as read | Tells WhatsApp the message was seen. |
| Is it text? | Text message? | Text continues; anything else goes to "Text only note". |
| Route | Prepare text for ALFRED, Decide route, Route to AI | Same rule set as the chat-only workflow. |
| Answer | Ask Gemini, Ask AI, Ask DeepSeek, Format reply | One model answers; the reply is tagged with the model and the reason. **Ask AI** calls the X-topics model. |
| Send | Send WhatsApp reply | Posts the answer back through the Cloud API. |
| Everything else | Text only note | A short bilingual "text only for now" reply. |

## What it deliberately does not do

No retries and no loops: if sending fails, the run fails and shows in the execution list. A loop here could message the owner repeatedly.

## Undo

Unpublish v2 and publish v1.
