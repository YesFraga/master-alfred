# inbound v3 (receipts only): first media step

**File:** [`workflows/whatsapp-inbound-v3-receipts-only.json`](../../workflows/whatsapp-inbound-v3-receipts-only.json) · **Nodes:** 37 · **Date:** 2026-11-29

## What it adds

The first workflow that understands photos and PDFs. A receipt photo is read by Gemini, saved to Drive and logged to a receipts sheet. It was replaced the same night by the [Inbox design](whatsapp-inbound-v3.md) after the design review described in [design decisions](../design-decisions.md).

## Node groups

| Group | Nodes | What happens |
|---|---|---|
| Front door and text | As in [v2](whatsapp-inbound-v2.md) | Unchanged, including Ask Gemini, Ask AI and Ask DeepSeek. |
| Sort | Message kind, Which kind? | Splits text, receipt photo or PDF, swipe-reply fix, and everything else. |
| Fetch | Get media URL, Download receipt, Receipt to base64 | Gets the file from Meta and prepares it for the model. |
| Read | Build receipt request, Read receipt (Gemini), Parse receipt | Gemini only, never the cheapest model. The result is cleaned: card numbers cut to the last four digits, any run of 12 or more digits replaced. |
| Save | Is it a receipt?, Save receipt (Drive + log), Receipt reply, Send receipt reply, Remember confirmation id | Writes the file and one log row, replies with a short confirmation and remembers the confirmation's message id so a swipe-reply can fix it. |
| Fix | Fix company (log), Fix reply | A swipe-reply with a company word updates the log. |

## Why it was superseded

One receipts log did not fit the rest of the assistant team. Other papers (insurance, job photos, equipment labels) needed owners too.

## Undo

Unpublish and publish v2.
