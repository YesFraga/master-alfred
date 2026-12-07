# inbound v3: the Inbox design

**File:** [`workflows/whatsapp-inbound-v3.json`](../../workflows/whatsapp-inbound-v3.json) · **Nodes:** 39 · **Date:** 2026-11-29

## What it adds

A redesign around one shared **Inbox** sheet. Every photo, PDF or short video becomes one row naming the specialist assistant that owns it. Each assistant reads its own rows on its own schedule. n8n never writes to the assistants' own sheets.

## Node groups

| Group | Nodes | What happens |
|---|---|---|
| Front door and text | As in [v2](whatsapp-inbound-v2.md) | Unchanged, including Ask Gemini, Ask AI and Ask DeepSeek. |
| Sort | Message kind, Which kind? | Text, media, video, fix, or unsupported. |
| Fetch | Get media URL, Download media, Media to base64, Is video?, Video row | Gets the file. Videos are only fetched when the caption asks to save them; **Video row** logs them without an AI read. |
| Read | Build media request, Read media (Gemini) | Gemini classifies the document into one of a fixed list of types and extracts a few fields. Prompt text is redacted in this public copy. |
| Decide | Media to Inbox row | Cleans the answer, picks the company (caption first, then the document, then a weak card hint), picks the owner assistant, decides whether to keep the file, and builds a fingerprint for duplicate detection. Lookup tables are redacted in this public copy. |
| Health stop | Medical?, PULSE note | A health paper stops here: nothing stored, nothing logged, and the reply points to the health assistant in the app. Caption words that suggest a health paper stop the flow even before download. |
| Log | Log to Inbox, Inbox reply, Send inbox reply, Remember confirmation id | One row and one short confirmation. The confirmation's message id is remembered so a swipe-reply can fix the row. |
| Fix | Fix (Inbox), Fix reply | A swipe-reply with a company or assistant word corrects the row and the duplicate register. |

## Privacy rules built in

- Files are saved only for the assistants that need them, or when the caption says save. "Don't save" always wins.
- Tax forms are never kept in this system.
- Card numbers are cut to the last four digits.
- Successful runs are not kept in n8n's history. Failed runs are.

## Duplicate protection

A fingerprint of vendor, date, total and last four digits, plus the WhatsApp message id and the file hash. The same receipt arriving from WhatsApp and email is recognised.

## Tested

The build notes record 31 of 31 checks against a local n8n with mocked Meta and model services. The test script is not in this repository. See [testing](../testing.md).

## Undo

Unpublish v3 and publish v2.
