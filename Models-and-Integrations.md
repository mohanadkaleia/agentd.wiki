# Models and Integrations

## Provider neutrality

The domain runtime uses a provider-neutral model interface. The documented adapters are **Anthropic**, **Ollama**, and **scripted** (for tests). Provider SDKs should not leak into task, scheduler or policy packages; the repository documents an `internal/archtest` check for this boundary.

Examples from the README:

```bash
agentd -model ollama/qwen2.5:7b serve
agentd -model anthropic serve
agentd -model anthropic/claude-sonnet-5-5 -effort medium serve
```

Each run is pinned to one model. `-fallback-models` adds backups used only before a run's first reply, and an assignment's `models` policy can limit it to allowed or local-only models.

## Integration contract

External integrations belong at the **edges**, not inside the generic runtime:

- **Event adapters** push external observations into the durable inbox.
- **Tool adapters** advertise allowed operations and execute through the gateway.
- **Delivery adapters** drain the durable notification outbox (ntfy today).
- **MCP servers** add tools, and polled events, through configuration instead of code: see [MCP Integrations](MCP-Integrations).

## Gmail integration (implemented)

OAuth authorization is performed with PKCE and a loopback redirect; refresh-token storage uses macOS Keychain. Registered tools:

| Tool | Purpose | Effect |
|---|---|---|
| `gmail_search` | Locate messages | Read |
| `gmail_read` | Read a message | Read |
| `gmail_draft` | Prepare without sending | Write |
| `gmail_send` | Send to exactly one recipient | Write |

New mailbox messages can emit `gmail/email.received` events, and routing decides whether they create tasks. A send that Gmail cannot confirm is never retried: the task blocks until Gmail shows the message or a person resolves it. Reads are limited to the correspondents the policy lists. See [Runtime and Recovery](Runtime-and-Recovery).

## Other built-in tools

`web_read` fetches one public page (private and Tailscale addresses refused) and `portfolio_positions` reads an owner-kept holdings snapshot.

## HTTP API (implemented backend)

The README documents bearer-token endpoints for assignments, tasks/transcripts, approvals, notifications, event intake, activity (including SSE), usage, system status and emergency stop. Defaults to `127.0.0.1:7777`.

```bash
agentd serve -listen 127.0.0.1:7777
curl -H "Authorization: Bearer $(cat api-token)" \
    http://127.0.0.1:7777/api/assignments
```

The command center, a web app for desktop and phone, is served at `/` on the same address and uses this API through a browser session.

See [README.md](https://github.com/mohanadkaleia/agentd/blob/main/README.md) for up-to-date command-line flags and setup details.
