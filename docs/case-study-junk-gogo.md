# Case study: running MASTER ALFRED at a junk removal company

MASTER ALFRED was built to run Gerardo Fraga's own business first. Junk GOGO is a family-owned junk removal company serving Miami and Miami-Dade County, run by a very small team with one truck. This page describes how the system is used there, what changed in practice and what is still unfinished.

It is a single-company, single-owner story. It is not a claim about other businesses, and no customer or financial figures are shown.

## The situation

A small service business generates a steady stream of paperwork and photos:

- Fuel, dump-fee, toll and supply receipts, from the truck and from stores.
- Photos of jobs, equipment labels and property work.
- Insurance and certificate-of-insurance requests from buildings.
- Voice notes and quick questions from the owner while he is driving or on a job.
- Mixed English and Spanish in the same sentence.

The owner already lives in WhatsApp, and the records have to end up in ordinary spreadsheets that his team and his accountant can open. Before this system, items were scattered across email, photos, chat threads and memory, and sorting them was manual and easy to postpone.

## What was built

One private WhatsApp number that only the owner can use.

- **Send a photo or PDF.** The system reads it, classifies it (receipt, job photo, equipment label, insurance paper and so on), pulls out vendor, date and total, and writes one row to a shared Inbox sheet with the specialist assistant that owns that kind of work.
- **Send a voice note.** It is transcribed and then handled exactly like a typed message. The reply starts with what the system heard.
- **Ask a question.** The best-suited model answers, and sensitive topics always take the careful path.
- **Correct a mistake from the phone.** Swipe-reply to a confirmation with a company or assistant word and the row is fixed.

Behind the Inbox, specialist AI assistants each own an area: money and bookkeeping, truck and job operations, property and remodel work, insurance, taxes, marketing and so on. Those assistants are not in this repository. Each one is described here only as a consumer of Inbox rows. A daily profit-and-loss report is produced at the company from logged jobs and costs; that work is also outside these n8n exports and is not something a reader can verify here.

## What changed in practice

Qualitatively:

- A receipt is filed by photographing it. There is no separate step to sort it later.
- The same receipt arriving from WhatsApp and from email is recognised as one item.
- Items that need a person are flagged "needs review" instead of being guessed.
- The owner can see in every reply which model answered and why.

No time-saved or dollar figures are published, because none were measured in a way that would stand up.

## What the owner decided not to do

These were deliberate:

- No automatic messages to customers. The system answers the owner and logs data.
- No health papers stored, ever.
- No card numbers beyond the last four digits.
- No dependence on a single AI vendor.

## What went wrong, and what it taught

- A first receipts-only design was replaced the same night with the shared Inbox once it was clear every assistant needed its own items routed. See [design decisions](design-decisions.md).
- A model provider retired a model during the first test. The model gateway turned a possible rebuild into a one-line change.
- Receipt years were occasionally misread, which led to the date safety check in v4.

## Where it stands

| Item | Status |
|---|---|
| Text, photo, PDF and voice handling on WhatsApp | Live (v4 live since 2026-12-01 per the build notes) |
| Backups with off-site encrypted copy | In place; one restore test passed |
| Video understanding, longer caption instructions, failure alerts | [Roadmap](roadmap.md) |
| Use by other businesses | Not offered yet. This was built for, and is only proven in, the owner's own company |

## Why publish it

So the design can be judged on its own merits. The workflows are real exports with private details and the tuned prompts and keyword tables removed.
