# Baseet (بسيط) — Developer Wiki

> **Baseet** is the personal AI assistant; **`agentd`** is its Go-based runtime.
> The core idea is simple: assign a **responsibility**, not a series of prompts. You do that by
> talking to it: say what you want, and approve the draft it shows you.

Baseet is designed to stay available on a Mac mini, react to events, plan work with different language models, invoke tools through code-enforced permissions, and continue after restarts. The runtime is a modular Go process backed by SQLite, rather than a microservice cluster.

**Source of truth:** [ARCHITECTURE.md](https://github.com/mohanadkaleia/agentd/blob/main/ARCHITECTURE.md) and [README.md](https://github.com/mohanadkaleia/agentd/blob/main/README.md). This wiki is an **explanation of the current code and documented behavior**, with roadmap material explicitly identified as such. It is not evidence of a production deployment.

## How to read this wiki

1. **[Talking to the Agent](Talking-to-the-Agent)** — the conversation: how messages are answered, cards, what the agent can and cannot do from chat.
1. **[Architecture Overview](Architecture-Overview)** — the components and their relationships.
2. **[Domain Model](Domain-Model)** — Project, Responsibility, Task, Run, Action and Skill.
3. **[Event Pipeline](Event-Pipeline)** — why the assistant wakes up and what creates work.
4. **[Runtime and Recovery](Runtime-and-Recovery)** — the execution loop, checkpoints, and failure recovery.
5. **[Security and Policies](Security-and-Policies)** — tool permissions, approvals, and isolation boundaries.
6. **[Skills and Delegation](Skills-and-Delegation)** — how work is divided into helper tasks.
7. **[Models and Integrations](Models-and-Integrations)** — model adapters, Gmail, and the HTTP API.
8. **[Operations and Testing](Operations-and-Testing)** — trying it locally, macOS service, and verification.
9. **[Known Limits and Roadmap](Known-Limits-and-Roadmap)** — what exists and what remains.

## Mental model

```mermaid
flowchart TD
    A["Assignment: project or responsibility"] --> B["Events / schedules / follow-ups"]
    B --> C["Durable tasks"]
    C --> D["Checkpointed model run"]
    D --> E{"Policy gateway"}
    E -->|allowed| F["Tool / integration"]
    E -->|needs approval| G["Approval inbox"]
    F --> H["Persist outcome / notify / continue"]
    G --> H
```

**Project:** *Recover the airline refund* — finishes when an evidenced goal is reached or a person closes it.

**Responsibility:** *Watch my investment portfolio* — has no natural end; reacts to events and produces updates within a budget and notification policy. The live market adapter is **not built yet**.

## Three rules to remember

- An LLM **proposes** work; Go code **authorizes** actions.
- A task's completion is **not necessarily** a project's successful outcome.
- A process restart should resume persisted work, but providers without strong idempotency can have ambiguous external outcomes: consult [Known Limits](Known-Limits-and-Roadmap).

For hands-on commands, start with [Operations and Testing](Operations-and-Testing).
