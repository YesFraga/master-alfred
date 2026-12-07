# Testing

How each workflow was tested before it went live. The results below are quoted from internal test logs written when the versions were built. **The test scripts and fixtures are not in this repository, so these counts cannot be re-run or audited from the public copy.** Nothing here was run against real customer data.

## Approach

1. **Test the logic offline first.** Code nodes are run directly against example inputs.
2. **Test the whole flow locally.** A real n8n instance runs the workflow with mocked Meta and model services and fake keys. Mocks return realistic payloads, including failures.
3. **Check the file itself.** JSON parses, every connection points at a real node, every Code node passes a syntax check, and no secrets or addresses remain in the public file.
4. **Test from the owner's phone** with a short, written, step-by-step test script before the version is relied on.

Real keys and real numbers are never used in steps 1 to 3.

## Per workflow

| Version | What was tested | Result |
|---|---|---|
| routing v1 | The exact "Decide route" Code node against 31 example messages in English and Spanish: sensitive topics, forced model prefixes, X topics, Google and voice topics, Meta topics and everyday questions. A sensitive topic must win even when another model is forced. | All 31 passed. |
| inbound v1 | A written phone test script covering the verification handshake, signature handling, non-owner senders and delivery receipts. | Run by hand when the version went live. No separate results file was kept. |
| inbound v2 | A written phone test script covering text routing through WhatsApp, the "text only" reply and mark-as-read. | Run by hand when the version went live. No separate results file was kept. |
| inbound v3 (receipts only) | Built and tested the same night, then replaced by the Inbox design. | No separate results file was kept. |
| inbound v3 | Local n8n with mocked Meta and model services. Photo and PDF classification across document types, owner assignment, file-keep rules (including "save" and "don't save" overrides), health papers stopping before download and storing nothing, long account numbers scrubbed, duplicate receipts and near-duplicates, a repeated delivery of the same message, a model outage, swipe-reply fixes, unsupported message types, and text routing unchanged from v2. | 31 of 31 passed. |
| inbound v4 | Voice: audio detected as voice, request shape, download failure, unsupported or too-long audio, transcript routed exactly like the same typed text, "I heard" prefix for voice only, empty or no-speech results. Dates: today's date is supplied to the model, and a table of year-correction cases (old years, future dates, leap day, invalid dates, dates that should not change). Everything from v3 unchanged. Structure: JSON parses, all connections valid, 17 Code nodes pass a syntax check, no secrets or addresses in the public file. | 49 offline checks passed. |

## What the mocks cannot prove

- The live Meta and model providers can behave differently from mocks. That is why a phone test follows every local test.
- Offline tests of model output check how the workflow handles answers, not how smart the model is.

## Gaps

- No automated test suite runs on every change yet. Tests were run by hand against the version being built. A repeatable test harness is on the [roadmap](roadmap.md).
- Test scripts and fixtures are not in this repository (some fixtures contained real-world example documents). Treat the pass counts as a record of work, not as evidence you can reproduce here.
