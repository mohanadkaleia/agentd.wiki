# Runtime, Actions and Crash Recovery

## Task execution lifecycle

```mermaid
stateDiagram-v2
    [*] --> ready
    ready --> running : claim lease
    running --> waiting_approval
    running --> waiting_event
    running --> retryable
    running --> blocked
    running --> completed
    waiting_approval --> ready : approval decision
    waiting_event --> ready : event / wake-up
    retryable --> ready : retry due
    running --> ready : lease recovered safely
```

A task is not the same as a run. A **task** is durable work. A **run** is one checkpointed conversation carrying out that work. The documented runtime resumes a run after a crash rather than restarting its model reasoning from scratch.

## Walkthrough of a single run

1. The worker atomically claims an eligible task, holding a lease and version.
2. Runtime loads assignment state, skill instructions and previous run messages.
3. A selected model adapter gets a provider-neutral request.
4. Response and proposed tool calls are recorded in persistent state.
5. The gateway persists each action **before** execution (`run:step:call`).
6. Policy and current lease must allow dispatch; approvals may interrupt the run.
7. A tool returns or remains ambiguous; action and transcript are checkpointed.
8. Runtime either continues, delegates, waits, retries, blocks or completes the task according to evidence.

## Why the action ledger matters

Suppose Gmail sends a message, but the process is killed before recording Gmail's response. A naive system retries, potentially sending a duplicate. Baseet instead stores an action ID first and calls `Reconcile` for an uncertain dispatch.

```mermaid
flowchart TD
    P["Persist action"] --> A{"Allowed?"}
    A -->|No| B["Deny / wait for approval"]
    A -->|Yes| D["Dispatch tool"]
    D --> E{"Result recorded?"}
    E -->|Yes| S["Mark known outcome"]
    E -->|Crash / timeout| R["Reconcile with provider"]
    R -->|Confirmed success| S
    R -->|Confirmed absent| C["Retry only if safe"]
    R -->|Uncertain| H["Block or escalate"]
```

**Important current limitation:** the Gmail implementation checks Sent/Drafts with a short retry window, and the repository explicitly warns that longer search-index lag can still permit a duplicate send. This should be hardened to distinguish *confirmed not sent* from *unknown*. See the first P0 issue in the accompanying issue backlog.

## Leases and concurrency

`internal/tasks` owns atomic claims and versioned transitions; runtime heartbeats renew ownership. Dispatch and model-step writes are intended to be fenced against the current lease. Stress tests should verify that a reclaimed task and a stale worker cannot both perform consequential actions.

## Recovery contract

- Event IDs and origin keys avoid duplicate events and generated tasks.
- Conversation checkpoints avoid repeating model steps.
- Action ledger and reconciliation protect external side effects, subject to provider limitations.
- Approval hashes prevent an altered action from piggybacking on an earlier approval.
- A durable emergency-stop flag prevents new task/model/tool dispatch while retaining incoming work.

For the canonical claims and known exceptions, see [ARCHITECTURE.md](https://github.com/mohanadkaleia/agentd/blob/main/ARCHITECTURE.md).
