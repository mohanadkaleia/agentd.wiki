# Domain Model

The central concept is an **Assignment**: something the user makes Baseet accountable for. There are two kinds.

| Concept | Lifetime | Example |
|---|---|---|
| **Project** | Finite; completed or cancelled | Recover a refund |
| **Responsibility** | Continuous; paused or revoked | Watch a portfolio and explain major changes |

```mermaid
classDiagram
    Assignment <|-- Project
    Assignment <|-- Responsibility
    Assignment "1" --> "many" Task
    Assignment "1" --> "many" Route
    Assignment "1" --> "many" Schedule
    Task "1" --> "many" Run
    Run "1" --> "many" Action
    Action "0..1" --> "1" Approval
    Task ..> Skill : loads instructions
    Task --> Task : delegates / follows up
```

## The records

- **Assignment** — objective, status, policy, budget and agent-maintained state.
- **Project** — an assignment with completion criteria; it is not meant to run forever.
- **Responsibility** — periodic budget and notification policy are required; it has no completed state.
- **Route** — deterministic matching of an external event to an assignment's task work. May coalesce events by a field.
- **Schedule** — recurring wake-up, with missed intervals consolidated after downtime.
- **Event** — untrusted external fact, stored once by `(source, external_id)`.
- **Task** — durable unit of work with objective, tools allowlist, limits and lifecycle.
- **Run** — checkpointed model conversation executing a task; can resume after crash.
- **Action** — individual tool proposal with an idempotency key, policy check and recorded outcome.
- **Approval** — human consent to exactly one action argument hash, with expiration.
- **Notification** — a durable outbox entry, not yet necessarily delivered externally.
- **Skill** — Markdown know-how and tool expectations; no scheduling or permission authority.

## Three levels of success

1. **Action success** — for example Gmail returned a message identifier.
2. **Task success** — a unit of work satisfied its declared evidence requirements.
3. **Project success** — the user's desired goal was confirmed (for example, a refund posted).

These are not interchangeable. Today the code documents tool evidence checks, but **automatic project completion from completion criteria is not built**. It remains a roadmap item.

## Budget and pause behavior

Responsibilities require periodic budgets. Exhausting a budget can pause an assignment until the next period; a user pause remains until manually resumed. This differs from project cancellation or responsibility revocation.

See [original domain schema and invariants](https://github.com/mohanadkaleia/agentd/blob/main/ARCHITECTURE.md).
