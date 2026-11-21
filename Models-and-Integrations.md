# Models and Integrations

## Provider neutrality

The domain runtime uses a provider-neutral model interface. The documented adapters are **Anthropic**, **Ollama**, and **scripted** (for tests). Provider SDKs should not leak into task, scheduler or policy packages; the repository documents an `internal/archtest` check for this boundary.

Examples from the README:

```bash
agentd -model ollama/qwen2.5:7b serve
agentd -model anthropic serve
agentd -model anthropic/claude-sonnet-5-5 -effort medium serve
```

**Current vs. planned:** choosing a provider per service run is supported. More sophisticated cost/capability-based dynamic routing between providers is a future enhancement.

## Integration contract

External integrations belong at the **edges**, not inside the generic runtime:

- **Event adapters** push external observations into the durable inbox.
- **Tool adapters** advertise allowed operations and execute through the gateway.
- **Delivery adapters** drain the durable notification outbox. This category is planned, not yet shipped in the documented code.

## Gmail integration (implemented)

OAuth authorization is performed with PKCE and a loopback redirect; refresh-token storage uses macOS Keychain. Registered tools:

| Tool | Purpose | Effect |
|---|---|---|
| `gmail_search` | Locate messages | Read |
| `gmail_read` | Read a message | Read |
| `gmail_draft` | Prepare without sending | Write |
| `gmail_send` | Send to exactly one recipient | Write |

New mailbox messages can emit `gmail/email.received` events, and routing decides whether they create tasks. Gmail reconciliation still has the documented search-index-lag risk. See [Runtime and Recovery](Runtime-and-Recovery).

## HTTP API (implemented backend)

The README documents bearer-token endpoints for assignments, tasks/transcripts, approvals, notifications, event intake, activity (including SSE), usage, system status and emergency stop. Defaults to `127.0.0.1:7777`.

```bash
agentd serve -listen 127.0.0.1:7777
curl -H "Authorization: Bearer $(cat api-token)" \
    http://127.0.0.1:7777/api/assignments
```

A consumer-friendly web/mobile dashboard is not the same thing as the API; the finished UI remains a proposed milestone.

See [README.md](https://github.com/mohanadkaleia/agentd/blob/main/README.md) for up-to-date command-line flags and setup details.
