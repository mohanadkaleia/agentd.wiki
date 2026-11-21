# Event Pipeline: How Baseet Becomes Proactive

**The agent is always available; its language model is not called continuously.** Events and deadlines determine when work exists.

```mermaid
sequenceDiagram
    participant External as External source
    participant Inbox as Event inbox
    participant Router as Route matcher
    participant DB as SQLite tasks
    participant Worker as Runtime worker
    participant Model as LLM
    External->>Inbox: source + kind + external id + payload
    Inbox->>Inbox: deduplicate (source, external id)
    Inbox->>Router: eligible event
    Router->>Router: match and optionally coalesce
    Router->>DB: create/link task (origin key)
    DB->>Worker: lease when ready
    Worker->>Model: context + skills + assignment state
    Model-->>Worker: reasoning / proposed tools
```

## Sources of tasks

1. A user creates a task or assignment.
2. An external **event** matches a deterministic route.
3. A **recurring schedule** becomes due.
4. The agent creates a **follow-up** deadline through `schedule_followup`.
5. A parent task **delegates** work to a child task.

Each system-created task has an origin key to avoid duplicate task creation after retries and restarts. Routes can group events by a field such as `symbol` so ten price updates result in one investigation rather than ten simultaneous runs.

When new events are linked to an already-running task, the runtime has a `task_events` path so the agent must handle them before finishing if policy permits.

## Example A: Flight refund email (current integration)

1. Gmail's inbox watcher detects a new message and emits `gmail/email.received`.
2. A route matches the project based on configured event properties.
3. A durable task is created or an existing related task is updated.
4. The worker reads allowed context and may propose `gmail_read` / `gmail_draft` / `gmail_send`.
5. The gateway applies the tool allowlist, address scope, rate limits and approval requirements.
6. Outcome and next follow-up are persisted. A notification may enter the outbox.

## Example B: Portfolio movement (planned integration)

A market source would emit `market/price.moved`; a news source would emit `news/article.published`. The portfolio responsibility's routes can group by `symbol`, invoke research skills and produce a notification candidate. The source adapters and real holdings reader **do not exist yet** in the documented implementation; only the example responsibility configuration and generic runtime are available.

## Efficiency and costs

Dedupe → deterministic match → coalesce → origin-key task → bounded model run → notification suppression. Each stage reduces pointless model calls or alerts.

See [architecture event flow](https://github.com/mohanadkaleia/agentd/blob/main/ARCHITECTURE.md) and [example configuration](https://github.com/mohanadkaleia/agentd/blob/main/docs/examples/portfolio-intelligence.json).
