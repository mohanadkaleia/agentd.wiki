# MCP Integrations

agentd can use any [Model Context Protocol](https://modelcontextprotocol.io) server's tools without
new Go code: a local server it starts, or a hosted one such as Slack's or Google Workspace's. Setup,
the decision table for each tool and worked examples are in
[docs/mcp.md](https://github.com/mohanadkaleia/agentd/blob/main/docs/mcp.md).

## What stays true

- **Installing a server grants nothing.** A tool runs only when an assignment's policy has a rule for it, and only under the exact definition you accepted (`agentd mcp review`, `agentd mcp accept`). A server that changes a tool's description stops that tool until you look again.
- **A tool is a write unless you say it reads.** Server hints are shown, never trusted.
- **No duplicates on a guess.** An interrupted write blocks its task, unless you declared it idempotent or gave agentd a lookup that can find it again by a marker.
- **Servers get nothing back.** No model access, no prompts to you, no files, no agentd environment or keys.
- **Outages are boring.** A server that is down or needs sign-in makes its calls wait, with no model calls; agentd restarts it with backoff and tells you if it gives up.
- **Events without the model.** A `poll` turns a read tool's new items into inbox events; routes decide whether they become tasks.

## Commands

| Command | What it does |
|---|---|
| `agentd mcp list` | Each server's state, tools by review status, scopes, polls |
| `agentd mcp review` / `accept` | Review new or changed tool definitions, then accept them |
| `agentd mcp auth <server>` | Sign in to a hosted server in your browser (OAuth) |
| `agentd mcp test <server>` | Connect and list tools, calling nothing |
| `agentd mcp check` | Validate the config and check every secret resolves |
| `agentd mcp restart <server>` | Reconnect a server and forget its failures |

The command center has a Tools page with the same health view and a review screen.
