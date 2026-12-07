# How routing works

MASTER ALFRED answers questions by sending each message to one of three models. The choice is made by an ordered rule list in one n8n Code node ("Decide route"), not by a model. That makes the path predictable and cheap to test. The exact keyword lists behind the rules are not in this public copy; the rule order and the node structure are.

## Why rules and not "let the AI choose"

- **Predictable.** The same message always takes the same path. A sensitive question can never be sent to a cheap model by accident.
- **Free and instant.** No model call is spent on deciding.
- **Testable.** Every rule has offline test cases (see [testing](testing.md)).
- **Auditable.** Each reply ends with a short tag naming the model and the reason, so a wrong route is visible to the owner immediately.

## The rule order (high level)

Rules run top to bottom and the first match wins.

| Order | Rule | Outcome |
|---|---|---|
| 1 | The message touches a sensitive area: money and payments, banking, taxes, passwords and codes, health, identity documents, crypto. English and Spanish. | Always Gemini. Never the cheapest model, even if another model was requested. |
| 2 | The owner started the message with a model name prefix. | That model, unless rule 1 applied. |
| 3 | The message is about X (the social network). | The model made for X topics. |
| 4 | The message is about Google services, voice or text messages. | Gemini, which is closest to those services. |
| 5 | The message is about Facebook, Instagram or other Meta products. | No model. The reply says that is not connected yet. |
| 6 | Everything else. | DeepSeek, the cheap everyday default. |

Sensitive topics are checked first on purpose: privacy beats cost and beats a manual override.

## What is deliberately not published

The exact keyword patterns behind each rule and the exact instructions given to each model are removed from this public copy and replaced with short placeholders. The structure (a code node, a switch, three model calls, a formatter) is intact so the design can be judged, but the tuned lists took real work and are part of what makes the system useful to the owner.

## Behaviors that matter

- **No silent fallback.** If a model fails, the reply says so. The system never quietly retries on a different model, because that could send a sensitive message somewhere it should not go.
- **Voice and text share one path.** A voice note is transcribed and then routed exactly like typed text, so the same privacy rules apply.
- **Chat only.** The models can answer. They cannot send messages, open accounts or take actions.
- **Models are interchangeable.** Workflows call a model alias on the model gateway, so a retired or replaced model is a one-line gateway change.

## Status

Routing rules are stable and covered by offline tests. A fallback model from a second provider for provider outages, with the safety rule above still enforced, is on the [roadmap](roadmap.md).
