# routing v1: chat-only routing

**File:** [`workflows/routing-v1.json`](../../workflows/routing-v1.json) · **Nodes:** 8 · **Date:** 2026-11-26

## What it adds

The first MASTER ALFRED workflow. A chat box in n8n sends a message through the routing rules to one of three models and shows the answer. It exists to prove the routing logic before anything touches WhatsApp or real data.

## Node groups

| Group | Nodes | What happens |
|---|---|---|
| Input | Chat with ALFRED | n8n's built-in chat trigger. |
| Decide | Decide route | A Code node holding the ordered rules. It outputs the chosen model, a short reason, and the message to send. See [how routing works](../how-routing-works.md). |
| Branch | Route to AI | A switch with one output per model plus "no model". |
| Answer | Ask Gemini, Ask AI, Ask DeepSeek | Three HTTP requests to the model gateway. **Ask AI** is the node that calls the model used for X topics (the public copy uses the alias `ai`). |
| Output | Format reply | Appends a short tag saying which model answered and why. |
| Notes | Read me | Sticky note with the version's notes. |

## What it deliberately does not do

No actions, no WhatsApp, no files, no memory. It cannot send messages or touch accounts.

## Tested

The build notes record 31 offline example messages against the exact "Decide route" Code node. The test script is not in this repository, so that count cannot be re-run from here. See [testing](../testing.md).

## Undo

Unpublish the workflow. Nothing else depends on it.
