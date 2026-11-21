# Architecture Overview

## Why a modular monolith?

The current design uses **one Go process** and **one SQLite database**. That is appropriate for a single always-on Mac mini: no distributed broker or orchestration cluster is required. Persistent state makes the process restartable, while bounded workers provide concurrency.

```mermaid
flowchart TD
    U["CLI / HTTP API / future phone UI"] --> A["Assignments and approvals"]
    X["Gmail / other event sources"] --> I["Durable event inbox"]
    I --> S["Scheduler: routes, grouping, due times"]
    S --> Q[("SQLite: tasks / events / runs")]
    A --> Q
    Q --> R["Runtime: lease tasks, checkpoint model steps"]
    R --> M["Provider-neutral model adapter"]
    R --> G{"Policy gateway"}
    G -->|allow| T["Tool registry: Gmail / notify / state / follow-up"]
    G -->|approval| P[("Approvals")]
    T --> L[("Action ledger and durable outbox")]
    L --> Q
    R --> D["Delegated child tasks"]
    D --> Q
```

## Component map

| Package | Responsibility |
|---|---|
| `internal/assignments` | Project and Responsibility lifecycle, policies, assignment state |
| `internal/tasks` | Task queue, atomic leases, transitions, wake-ups |
| `internal/runtime` | Model execution loop, step checkpoints, budgets and recovery |
| `internal/model/*` | Provider-neutral request/response types and model adapters |
| `internal/scheduler` | Deduplicated events, routes, grouping and due work |
| `internal/gateway` | Side-effect ledger, policy decisions, approvals and reconciliation |
| `internal/policy` | Default-deny tool rules, budget and rate-limit policy |
| `internal/delegation` | Child tasks and wait-for-workers coordination |
| `internal/notify` | Durable, deduplicated notification outbox |
| `internal/skills` | Reusable Markdown instructions loaded into a task |
| `internal/integrations/gmail` | Gmail OAuth, read/search/draft/send tools and inbox watcher |
| `internal/api` | Token-authenticated HTTP endpoints and SSE activity stream |
| `internal/system` | Durable emergency-stop flag |
| `internal/store`, `migrations/` | SQLite and schema changes |
| `internal/overview` | Assignment state, spend, activity and next expected action |

These package boundaries are taken from [ARCHITECTURE.md](https://github.com/mohanadkaleia/agentd/blob/main/ARCHITECTURE.md).

## Control plane vs. execution plane

**Control plane:** assignment definitions, resource policies, event routing, scheduling, budgets, approvals and emergency-stop decisions. This should be deterministic whenever possible.

**Execution plane:** a model run makes judgments and proposes tool calls. Tools are invoked only after the gateway checks the current policy and records an action.

The critical separation is that the model never gets to grant itself new permissions. Even `notify` and `update_state` are modeled as tools behind the gateway.

## Status at the snapshot

Implemented/documented: Go service, SQLite-backed state, generic model interface, Gmail adapter, basic HTTP API and SSE, event routes, schedules, durable child tasks, policies and approvals.

Not yet implemented per the architecture document: external notification delivery, live market/news adapters, and automatic project completion. A complete mobile dashboard is outside the documented backend surface.

Next: [Domain Model](Domain-Model) → [Event Pipeline](Event-Pipeline).
