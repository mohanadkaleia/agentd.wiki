# Talking to the Agent

The main way to work with Baseet is a conversation: in the terminal (`agentd chat`), in the
command center's web app, or from a paired Telegram bot. The agent keeps working alone between
messages, and every existing safety rule still applies.

**Source of truth:** [docs/chat.md](https://github.com/mohanadkaleia/agentd/blob/main/docs/chat.md)
and the Conversation section of [ARCHITECTURE.md](https://github.com/mohanadkaleia/agentd/blob/main/ARCHITECTURE.md).

## How a message is answered

```mermaid
flowchart TD
    A["Owner message (terminal, web, phone)"] --> B{"Slash command or reply to a card?"}
    B -->|yes| C["Handled by code: no model"]
    B -->|no| D["Turn task of the built-in front desk"]
    D --> E["Opening built by code: prompt, situation, summary, recent messages"]
    E --> F["Model: read tools, propose tools, forward owner words, pause"]
    F --> G{"Gateway"}
    G -->|"propose_*"| H["Proposal card: owner approves the exact draft"]
    G -->|read / forward / pause| I["Runs"]
    F --> J["Reply written when the turn completes"]
```

- Each owner message makes at most one turn, even across retries and crashes.
- Turns are ordinary tasks of the **front desk** responsibility, so they are leased, checkpointed,
  budgeted (5 USD per 30 days by default) and audited like any other work.
- Things that need the owner arrive as **cards**: approvals, proposals, questions from tasks,
  notifications, blocked work, unknown outcomes, completed projects, the emergency stop.

## What the agent can and cannot do from chat

| Can | Cannot |
|---|---|
| Answer from agentd's records | Approve or reject anything |
| Draft a job, policy, schedule, route or task for the owner to approve | Make a draft take effect without approval |
| Pass the owner's own words to running work | Write instructions to a task in its own words |
| Pause a job | Resume, unhalt, complete, cancel, revoke, confirm a criterion, accept an MCP tool |

Slash commands (`/status`, `/waiting`, `/approve`, `/answer`, `/tell`, `/halt`, ...) are run by
code and keep working when the model is down, the chat budget is used up or the emergency stop
is on.

## Talking to running work

- `/tell <task or job> <text>` gives a task the owner's words at its next step.
- A job allowed to use `ask_owner` can ask a question and wait without model calls; the answer
  becomes the tool result.

## On the phone

A Telegram bot can be paired with a one-time code. Only that account, in a direct chat, is heard.
How much is sent (minimal, summary, full) and whether the phone may widen authority (off by
default) are set per channel; local-only work is never sent beyond minimal.

## Tested

`internal/e2e` replays a week of working together through chat, with crashes, an emergency stop and
a used-up chat budget, and asserts zero duplicate emails, replies, assignments or notes. Safety
tests cover injected mail, a model trying to approve itself, and random interleavings of messages,
cancels, decisions, crashes and expiries.
