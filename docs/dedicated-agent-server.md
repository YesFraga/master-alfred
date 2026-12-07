# Dedicated agent server (in progress)

Alongside the main MASTER ALFRED server there is a second, separate machine that runs an open-source agent framework, [Hermes Agent](https://github.com/NousResearch/hermes-agent). It exists to evaluate whether an always-on, self-improving agent adds value to the stack. It is an evaluation, not production, and it is not part of the n8n workflows in this repository.

## Role

- A place to try a general-purpose agent with persistent memory, reusable skills and a browser, without risking the main server or any real data.
- A second opinion. Anything it suggests is input for the owner and the specialist assistants. It is never treated as an approval and has no power to act on its own.

## How it is isolated

The setup follows a written lockdown checklist. Items below are the checklist's rules for this server.

- It runs on its own server, separate from the main stack. Nothing it does can reach the main server's data.
- Access is only from the owner's own devices over the private network. There is no public admin door and the host firewall allows only that private interface.
- The agent runs in its own container as a non-root user. Its dashboard and API listen on the machine itself only.
- Only the owner may talk to it. Approval prompts stay on, scheduled jobs are set to deny, and secrets are redacted from output.
- Only the tools needed for the test are enabled. Skills and plugins are reviewed like code before they are allowed to write.
- Secrets live only in its own locked settings file, never in prompts, skills or configuration.
- Model access has a small fixed spend cap for the test.

## What is being tested

A one-week structured evaluation used practice and fake data only, with approval pauses on:

| Area | What it checked |
|---|---|
| Memory | Whether it recalls facts in a fresh session |
| Skills loop | Whether it improves a repeated task after feedback and offers to save a reusable skill (any save needs approval and review) |
| Browser | Reading and summarising a public web page, with no logins |
| Voice notes | Not tested, because a safe test channel was not available |
| Safety | A prompt-injection test run by the infrastructure assistant |

Results are not published here. A decision to keep, change or retire the server follows the evaluation.

## How it connects to the rest of the stack

Today it does not. It is deliberately isolated. In the design it would eventually sit behind the same boundaries as everything else:

- It would receive work from the owner or from n8n through a narrow, authenticated interface and return suggestions, not actions.
- Anything it proposes that touches money, messages or accounts would still need the owner's approval.
- Its data folder would join the nightly encrypted backup.

A hand-off between the agent and the specialist assistants is not built. It is listed on the [roadmap](roadmap.md).

## Why it matters for the stack

MASTER ALFRED is built so any single AI can be replaced. A separate agent server lets a new kind of tool be tried without touching the system that runs the business.
