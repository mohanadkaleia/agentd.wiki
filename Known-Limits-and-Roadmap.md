# Known Limits and Roadmap

This page explicitly separates **confirmed documented limitations** from **proposed engineering work**.

## Documented limits in the repository

1. **Gmail reconciliation:** after an ambiguous send, Sent/Drafts search can lag long enough that a duplicate remains possible.
2. **Notification delivery:** durable notification outbox exists, but no sender drains it to phone/email yet.
3. **Market/news adapters:** portfolio example is configured, but the live event sources are not built.
4. **Automatic project completion:** completion criteria exist in the domain model but do not yet automatically transition a project to completed.
5. **Mac account boundary:** installation currently runs in a user LaunchAgent; stronger non-admin isolation is the intended design.
6. **Concurrent budget reservations:** in-flight model calls can overshoot periodic limits by one call per worker.
7. **Emergency stop:** in-flight model requests can finish, though their resulting new tool calls cannot dispatch.

These are documented in [ARCHITECTURE.md](https://github.com/mohanadkaleia/agentd/blob/main/ARCHITECTURE.md).

## Proposed engineering roadmap

| Priority | Work | Result |
|---|---|---|
| P0 | Tri-state Gmail reconciliation | Unknown outcome never automatically re-sends |
| P0 | Explicit end-to-end outcome evaluation | Task evidence and project goal evidence distinguished |
| P1 | Reliable notification delivery | Important events actually reach the user |
| P1 | Dedicated non-admin service account | Better credential/filesystem isolation |
| P1 | Gmail least-privilege read scoping | Sensitive mailbox content constrained per assignment |
| P1 | Lease/recovery fault injection + CI | Concurrency guarantees tested continuously |
| P1 | Responsibility watchdog | Detect missed obligations and escalate |
| P1 | Web/mobile command center | Projects, approvals, audit, reports from the phone |
| P2 | Market/news source and holdings tools | First real Portfolio Intelligence responsibility |
| P2 | Dynamic model routing | Pick inference backend per task and constraints |
| P2 | Accurate concurrent budget reservation | No overshoot under worker concurrency |

This backlog is also supplied in the companion `issues.json` file, with detailed acceptance criteria and a GitHub publishing script.

## Desired outcome

Baseet should be measured by **fulfilled obligations, verified outcomes, missed follow-ups, incorrect/duplicate side effects, unnecessary notifications, and operator interventions**, not by the number of spawned agents.

Recommended initial acceptance test: let a narrowly authorized inbox-monitoring project run unattended across simulated provider timeouts, duplicate events, restarts and approval expiration before granting broader autonomy.
