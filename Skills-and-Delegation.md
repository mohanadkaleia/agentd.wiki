# Skills and Delegation

## Skill vs. responsibility

A **Responsibility** defines **what Baseet owns over time** (e.g., monitor a portfolio). A **Skill** describes **how it can perform an activity** (e.g., analyze a price movement and cite evidence). Skills are Markdown instructions and tool expectations, not schedulers or permission grants.

The implementation reads skills from a directory, for example `docs/examples/skills/`, and loads relevant instructions into the model's task context. The gateway still independently enforces the task tool allowlist and assignment policy.

## Durable delegation

```mermaid
flowchart TD
    P["Parent task: investigate unusual move"] --> D["delegate"]
    D --> R["Research child task"]
    D --> H["Holdings child task"]
    R --> A["Evidence and result"]
    H --> A
    A --> W["await_workers / resume parent"]
    W --> V["Parent verifies, summarizes and notifies"]
```

The current documented limits are **delegation depth ≤ 2** and **up to 3 active workers per parent**. Each child is a persisted task; waiting parents do not occupy a worker slot. Child tool permissions are constrained to subsets of their parents' tools.

## Why not spawn arbitrary goroutines?

Workers are **logical durable tasks**, not merely ephemeral in-memory threads. A crash must not orphan delegated work or cause the parent to forget which children it awaited.

## Future considerations (not all implemented)

- Per-worker explicit cost budgets and deadline propagation.
- Tool concurrency classes for browser/email/filesystem effects.
- Structured evidence formats so a parent can compare conflicting research results.
- Evaluation of helper-agent usefulness instead of spawning a team by default.

See [package map](https://github.com/mohanadkaleia/agentd/blob/main/ARCHITECTURE.md) and [README package layout](https://github.com/mohanadkaleia/agentd/blob/main/README.md).
