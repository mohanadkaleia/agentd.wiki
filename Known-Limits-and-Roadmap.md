# Known Limits and Roadmap

Updated 2026-11-21. The authoritative list is the "Known limits" section of [ARCHITECTURE.md](https://github.com/mohanadkaleia/agentd/blob/main/ARCHITECTURE.md).

## Shipped since the first version of this page

| Was listed as missing | Now |
|---|---|
| Gmail duplicate after an ambiguous send | A send Gmail cannot confirm is never retried; the task blocks until Gmail shows it or you resolve it. |
| Notification delivery | Notifications reach your phone through ntfy, with retries (`agentd ntfy setup`). |
| Automatic project completion | A project completes only on recorded evidence: a matching event, or `agentd confirm`. |
| Mac account boundary | `deploy/provision-user.sh` runs agentd as its own non-admin account (opt-in). |
| Concurrent budget overshoot | Workers reserve the worst-case cost first; overshoot is at most one call. |
| Responsibility watchdog | Missed obligations get one catch-up task and escalate after three misses. |
| Command center | A web app served by agentd, for desktop and phone. |
| CI | vet, gofmt, build, tests and the race detector on every push. |
| Dynamic model routing | Per-run model pinning, fallbacks before the first reply, local-only assignments. |
| Holdings tool | `portfolio_positions` over an owner-kept snapshot. |
| New tools need Go code | MCP servers: see [MCP Integrations](MCP-Integrations). |

## Limits that remain

1. **Writes with an unknown outcome need a person** unless the tool can prove what happened (Gmail, or an MCP tool with `reconcile`) or is declared idempotent.
2. **Keychain scope:** under the default install, anything running as you can read agentd's secrets. The separate-account install removes that.
3. **MCP read scope is by argument, not content**, and MCP config changes need a restart.
4. **Emergency stop:** a model call already in flight finishes, but none of its tool calls run.
5. **Market and news feeds** are not built: they need a licensed data provider (issue #11). An MCP server with a `poll` can serve as one.

## Desired outcome

Baseet should be measured by fulfilled obligations, verified outcomes, missed follow-ups, incorrect or duplicate side effects, unnecessary notifications, and operator interventions, not by how many agents it spawns.
