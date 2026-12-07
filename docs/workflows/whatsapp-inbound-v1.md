# inbound v1: WhatsApp front door, receive only

**File:** [`workflows/whatsapp-inbound-v1.json`](../../workflows/whatsapp-inbound-v1.json) · **Nodes:** 12 · **Date:** 2026-11-29

## What it adds

A secure way for Meta's WhatsApp Cloud API to deliver the owner's messages to n8n. It receives and logs only. It never replies.

## Node groups

| Group | Nodes | What happens |
|---|---|---|
| One-time verification | WhatsApp verify (GET), Verify token OK?, Send challenge (200), Reject (403) | Meta calls this once when the webhook is registered. The workflow echoes the challenge only if the verification value matches, otherwise it answers 403. |
| Receive | WhatsApp messages (POST) | The endpoint that receives every message. |
| Authenticate | Check signature, Signature valid?, Dropped: bad signature | Recomputes the HMAC-SHA256 signature of the raw body and compares it to the one Meta sent. The check is plain JavaScript so it needs no extra n8n settings. It fails closed: until the signing value is configured, every message is dropped. |
| Narrow | Extract message, Only owner | Ignores delivery and read receipts and keeps only messages from the owner's own number. |
| Hand-off | Next: route to ALFRED (v2) | A placeholder that marks where v2 plugs in. |

## What it deliberately does not do

It sends nothing back, so a mistake cannot message anyone. The execution list is the log.

## Undo

Unpublish. Meta will retry briefly and then give up; nothing is lost that was not already only a log.
