# Design decisions and lessons learned

The decisions below shaped MASTER ALFRED. Each lists what was chosen, why, and what was learned along the way. Several came from things that went wrong.

## 1. Plain sheets are the record; AI is a helper on top

**Decision.** Every item the system handles ends up as a row in an ordinary Google Sheet.
**Why.** If every AI is switched off, a person can still open the sheet and carry on. A model's memory is not an audit trail.

## 2. Rules choose the model, not a model

**Decision.** An ordered list of readable rules chooses between models.
**Why.** It is predictable, free and testable, and it lets "sensitive topics never go to the cheapest model" be a guarantee instead of a hope. See [how routing works](how-routing-works.md).

## 3. A model gateway so models can be swapped

**Decision.** n8n calls a model alias on one gateway.
**Lesson.** A provider retired a model during the very first gateway test. Because workflows used an alias, the fix was a single line in the gateway and a restart. The same design is why any single AI can be replaced.

## 4. No silent fallback

**Decision.** If a model fails, the reply says so. It does not quietly retry on another model.
**Why.** A silent fallback could move a sensitive message to a model it should never reach. A visible failure is cheaper than a hidden privacy leak. A provider's "high demand" error during the first test was a real example of a failure worth showing. A fallback that still respects the sensitive-topic rule is on the [roadmap](roadmap.md).

## 5. Build the data model before the features

**Decision.** The first media version logged receipts to a receipts sheet. It was replaced the same night with the Inbox design: one shared sheet, one row per item, an owner assistant on each row.
**Lesson.** The receipts log answered one question but the rest of the assistant team needed insurance papers, job photos and equipment labels routed too. Designing "who owns this item" first would have saved a build. Both versions are kept in this repository so the change is visible.

## 6. Keep the data, not the file

**Decision.** Extract the facts and discard the image unless an assistant needs it or the owner says to save it. Health papers are not stored at all. Card numbers are cut to four digits.
**Why.** What is not kept cannot leak. The row is usually all anyone needs.

## 7. Authenticate first, and fail closed

**Decision.** The very first step after receiving a request is the signature check, and a missing signing value drops everything.
**Why.** An accidentally unconfigured workflow should be silent, not open.

## 8. The model must be told today's date

**Lesson.** Vision models misread receipts and sometimes guess the wrong year. v4 passes today's date to the model and double-checks the year it returns, correcting any date that is more than about a year old or in the future. A note on the row says "year corrected" so a person can see it.

## 9. Show what was heard

**Decision.** Replies to voice notes start with the transcript.
**Why.** Speech recognition is imperfect, especially when Spanish and English mix in one sentence. Showing the transcript makes mistakes visible at no cost.

## 10. Do not keep what you do not need to debug

**Decision.** Successful runs are not kept in n8n's history. Failed runs are.
**Why.** Execution history is a copy of everything the owner sent. Keep the failures for debugging and nothing else.

## 11. Undo has to be one step

**Decision.** Each version states its undo: unpublish the new one, publish the previous one.
**Why.** Changes are made on a live number. A fast way back makes changes less scary.

## 12. Secrets never travel in text

**Lesson.** A gateway key was once pasted into a chat. It was rotated the same day, and the rule became that secrets move only through the password manager and hidden prompts, never through chat or documents. A hand-typed link also failed once because of one wrong character, so links and commands are copied from tool output and never retyped.

## 13. One thing at a time for the owner

**Decision.** Setup work asks the owner for one approval or one action at a time, in short steps, and everything that can be automated is.
**Why.** An owner running a business has little attention to spare. Long instruction blocks led to confusion, which led to the rule.

## 14. Account ownership

**Decision.** Every account behind the stack is opened in the owner's own name, not a company's.
**Why.** If a company is sold or a partner joins, the stack and the owner's personal brand stay with the owner. Companies using the stack get their own data and logins.

## 15. Reconstructed history is labelled

**Decision.** The real work happened before version control. This repository's history was rebuilt from saved exports and says so in the README.
**Why.** Honest labelling beats a polished fiction.
