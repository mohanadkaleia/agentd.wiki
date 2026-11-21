# Security and Policies

## Core security rule

**The LLM can propose actions; only the deterministic gateway may authorize them.** Tool outputs, email bodies, web pages and assignment state are data, not authority.

```mermaid
flowchart TD
    M["Model proposes call"] --> V["Validate tool + arguments"]
    V --> L["Task tool allowlist"]
    L --> P["Assignment policy, resource scope, rates, budget"]
    P --> D{"Decision"}
    D -->|allow| A["Persist/dispatch action"]
    D -->|approval| H["Exact-arguments human approval"]
    D -->|deny| N["Refuse action"]
    H -->|valid and unchanged| A
```

## Defense in depth

- **Default deny:** an unconfigured tool/action is not permitted.
- **Task allowlist:** even a trusted project may limit individual tasks and child tasks.
- **Resource checks:** Gmail send is limited to one recipient per action; policy can permit specific addresses.
- **Approvals:** decisions are bound to the exact arguments hash, action and expiry.
- **Rate limits and spend:** code-enforced limits reduce runaway behavior and unintended sends.
- **Audit logs:** actions, state updates and important decisions are persisted.
- **Emergency stop:** stops new model calls and tool dispatches, while the event intake continues.
- **Untrusted content:** email bodies are truncated/labeled untrusted; this helps but does not replace information-flow controls.

## Current isolation limitations

The provided macOS `launchd` installation is a **user-level LaunchAgent**. The documented target is a separate non-admin account, because processes running as the same Mac user may be able to access credentials stored in that user's keychain.

The HTTP API requires a bearer token and defaults to loopback. The README recommends binding it to the Mac's Tailscale address for remote access, **not** a public interface.

`gmail_search` and `gmail_read` resource policies deserve a deeper audit: the user should eventually be able to authorize reads for a specific project without granting access to unrelated mailbox content. This is a proposed improvement, not a claim that all read scoping is currently absent everywhere.

## Suggested threat-model tests

1. Malicious instructions in email bodies or search results cannot change policy.
2. An approved draft altered afterward cannot be sent with the original approval.
3. An expired approval is rejected.
4. A paused assignment cannot dispatch a consequential action.
5. A child worker never receives broader tools than its parent.
6. A stale worker after lease expiration cannot dispatch.
7. Unknown external action outcomes cannot be retried automatically.

See [architecture invariants and limits](https://github.com/mohanadkaleia/agentd/blob/main/ARCHITECTURE.md) and [Runtime and Recovery](Runtime-and-Recovery).
