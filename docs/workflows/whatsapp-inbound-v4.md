# inbound v4: voice notes and a receipt-year check

**File:** [`workflows/whatsapp-inbound-v4.json`](../../workflows/whatsapp-inbound-v4.json) · **Nodes:** 49 · **Date:** 2026-11-30

The latest version in this repository. Notes record it as live on WhatsApp from 2026-12-01. The live n8n canvas can differ from this export; see [roadmap](../roadmap.md).

## What it adds

1. A **voice branch**: audio is downloaded, transcribed by Gemini, and then follows exactly the same path as typed text. The reply begins with what was heard so a bad transcript is obvious. Transcripts are never logged or stored.
2. A **receipt-year check**: Gemini is given today's date, and a receipt date more than about 400 days old or in the future is corrected to the current year with a "year corrected" note on the row.

## Node groups (added in v4)

| Group | Nodes | What happens |
|---|---|---|
| Voice fetch | Get voice URL, Download voice, Voice to base64 | Gets the audio from Meta. |
| Voice request | Build voice request, Got audio? | Checks the audio type and size and builds the transcription request. Unsupported or too-long audio gets a polite reply with a short reason. |
| Transcribe | Transcribe voice (Gemini) | Gemini only. |
| Back to text | Voice to text, Heard it?, Voice not read, Add heard line | A clean transcript joins the normal text path. An unreadable one gets a "try again or type it" reply. |
| Year check | inside Build media request and Media to Inbox row | Passes today's date to the model and post-checks the date it returns. |

All other groups are unchanged from [v3](whatsapp-inbound-v3.md), including Ask Gemini, Ask AI and Ask DeepSeek on the text path.

## Tested

The build notes record 49 offline checks, plus a structure check of every node and connection and a syntax check of all 17 Code nodes. The test script is not in this repository. See [testing](../testing.md).

## Undo

Unpublish v4 and publish v3.
