# Operations and Testing

## Try it locally

From the repository root, with Ollama installed:

```bash
go build -o bin/agentd ./cmd/agentd
./bin/agentd create docs/examples/first-job.json
ollama pull qwen2.5:7b
./bin/agentd -model ollama/qwen2.5:7b serve -listen 127.0.0.1:7777
./bin/agentd status
```

`first-job.json` reads the Go blog once a day and summarizes the newest post. Crash recovery and
reconciliation are exercised by the test suite (`internal/runtime`, `internal/e2e`), not by a
manual demo.

Portfolio responsibility configuration:

```bash
./bin/agentd -skills docs/examples/skills create \
    docs/examples/portfolio-intelligence.json
./bin/agentd show <assignment-id>
```

That config exercises the generic responsibility machinery; live market data and delivery sources must still be implemented.

## Development checks

```bash
go test ./...
go test -race ./...
go vet ./...
go build ./cmd/agentd
```

These are recommended local checks. This wiki package was authored from public repository documentation; **we did not execute the repository tests here**.

## Run on macOS

```bash
deploy/install.sh ollama/qwen2.5:7b
# Optional, for remote access over an existing trusted Tailscale network:
deploy/install.sh --listen tailscale:7777 ollama/qwen2.5:7b
deploy/uninstall.sh
```

The installation uses `launchd` and retains SQLite state on uninstall according to the README. Avoid binding the authenticated API to every interface. Consult the actual `deploy/` scripts before modifying service credentials or users.

## Troubleshooting principles

- **Nothing wakes:** check event source, deterministic routes, schedules, budget and assignment status.
- **Task stuck:** inspect lease/retry state and approvals, not just the model transcript.
- **Duplicate work:** inspect event `(source,id)`, task origin key, action ID and reconciliation history.
- **Notification not reaching phone:** outbox entries currently need a delivery adapter.
- **Unexpected cost:** inspect assignment period budget and per-model usage.

See [README.md](https://github.com/mohanadkaleia/agentd/blob/main/README.md) and [ARCHITECTURE.md](https://github.com/mohanadkaleia/agentd/blob/main/ARCHITECTURE.md).
