# Architecture & Contributing

---

## Hexagonal Architecture Overview

Aura Tracker GCP follows the [Hexagonal Architecture](https://alistair.cockburn.us/hexagonal-architecture/) pattern (Ports & Adapters). The central boundary is `ports/gcp_service.go`.

```
cmd/aura-tracker-gcp/main.go
        │
        ├── SSE auth / request limits / graceful shutdown
        │
        ▼
┌───────────────────────────────────────────┐
│  internal/mcp/          (protocol layer)  │
│  - server.go                              │
│  - registry.go                            │
│  - tools/*.go                             │
│  - prompts/                               │
│  - protocol_guard.go                      │
└───────────────┬───────────────────────────┘
                │  imports narrow interfaces ↓
        ports/GCPService  (interface boundary)
                │  implemented by ↓
┌───────────────▼───────────────────────────┐
│  internal/gcp/          (GCP adapter)     │
│  - *.go  (one file per domain)            │
│  - modules.go  (client dependency map)    │
└───────────────────────────────────────────┘
                │  calls ↓
        Google Cloud SDK + REST APIs
```

**Key invariant:** `internal/mcp` never imports `internal/gcp`. This is verified by:

```bash
go build ./internal/mcp/...  # compiles zero GCP SDK code
```

### Additional layers

| Layer | Package | Purpose |
|-------|---------|---------|
| Safety decorator | `internal/safety/` | Wraps `GCPService`; enforces two-step confirmation for mutations |
| Request metadata | `internal/requestmeta/` | Carries authenticated principal, MCP session, actor, and correlation IDs without coupling application packages to HTTP |
| Anonymization | `internal/anonymize/` | Fail-closed scrubbing for results, structured content, errors, resources, and prompts |
| Incident reasoning | `internal/diagnostics/` | Bounded, deterministic incident correlation over a narrow data-source interface |
| Cost reasoning | `internal/costreasoning/` | Historical comparison, deterministic drivers, optional evidence enrichment, and response caching |
| Drift comparison | `internal/drift/` | Cross-environment collection, normalization, matching, field comparison, and explicit coverage |
| Models | `pkg/models/` | Shared request/response structs (no GCP SDK types) |
| Ports | `ports/` | `GCPService` interface + `DLPService` interface |

### Boundary invariants

- The environment wrapper validates project IDs and project-bearing resource names before adapter calls. A configured environment cannot be used to escape into another project.
- SSE authentication lives at the transport boundary. The safety layer consumes only request metadata and remains transport-independent.
- Authenticated SSE session IDs are bound to canonical token issuer/subject and audience. Live streams remain process-local, so horizontal deployments require one instance or session-affine routing.
- Mutation previews are stored in memory with TTL, capacity, owner/session scope, and an execution lease. Adapter methods independently enforce state-version guards.
- Local, DLP, chained, and project-ID privacy paths fail closed on opaque or unsupported MCP content; pre-dispatch errors never reflect arbitrary identifiers.
- Graph collection caches immutable supersets; request-specific filtering/truncation occurs afterward and rebuilds edge/group references.
- Drift comparison resolves both configured environments independently, normalizes environment-local references, and never treats a partial collector as proof that a resource is absent.
- When the cost module is active, cost-source configuration is compiled after environment resolution into an immutable workload-project-to-source map. Billing table discovery and queries use only the selected source; BigQuery clients are reused by query project, no default-source fallback exists, and query/export project IDs are registered as mandatory MCP output replacements.
- Adapter construction cleans up partially initialized clients, and `Close` is safe to call more than once. `main` returns errors through `run()` so deferred cleanup executes before process exit.

---

## Adding a New Tool

Follow these six steps from the repository's contributor guidance:

**1.** Add input/output structs to `pkg/models/<domain>.go`

**2.** Add the method signature to `ports/gcp_service.go`

**3.** Implement the method on `gcpAdapter` in `internal/gcp/<domain>.go`
   - Call `a.rateWait(ctx, "domain.Method")` first
   - Call `a.withTimeout(ctx)` and `defer cancel()`
   - Exhaust paginated APIs or expose an opaque `next_page_token`; never silently return only the first page
   - Bound any regional or per-resource fan-out and return partial collection errors explicitly
   - Wrap errors with `wrapGCPError("domain.Method", err)`

**4.** Create the tool definition + handler in `internal/mcp/tools/<domain>.go`
   - Use `mcp.NewTypedToolHandler(t.handlerFunc)` for automatic arg binding
   - Call `handleServiceError(toolName, err)` on service errors
   - Declare `mcp.Required()` parameters before optional ones — declaration order becomes JSON Schema order
   - Put numeric/string/array bounds in the JSON Schema and repeat essential validation at the adapter boundary
   - Return structured JSON for structured responses; do not format Go structs with `%+v`

**5.** Add the tool to `GetTools()` on the domain's `*Tools` struct

**6.** If adding a new domain, also add it to:
   - `internal/gcp/modules.go` (`moduleClientDeps`)
   - `internal/mcp/registry.go` (`AllModules`)
   - `internal/mcp/permissions.go` (`modulePermissions`)
   - `scripts/setup-iam.sh` (matching API/role capability mapping)

Application-layer reasoning engines such as `internal/diagnostics`, `internal/costreasoning`, and `internal/drift` must depend on narrow interfaces satisfied by `ports.GCPService`; they must not import `internal/gcp`.

For a new mutation, add the method to `SafetyDecorator`, store the exact preview request, bind its plan to `requestmeta`, add a server-side drift/version guard, and test dry-run side effects, replay, concurrent confirmation, failed-execution retry, and no-op behavior.

### Error handling contract

| GCP error | Adapter output | Handler output | LLM sees |
|-----------|---------------|----------------|----------|
| REST 401/403 or gRPC `PermissionDenied`/`Unauthenticated` | `*PermissionDeniedError` with extracted IAM permissions where available | structured error result | `IsError: true` + missing permissions |
| REST/gRPC not found | `*NotFoundError` | structured error result | `IsError: true` + message |
| REST 408/429/5xx or transient gRPC status | `*RetriableError` (Recommender quota has a more specific typed error) | structured retriable result | retry guidance, including `retry_at` for Recommender quota |
| Other error | wrapped `error` | `return nil, err` | generic JSON-RPC internal error |

---

## Running Tests

```bash
# Always use -race
go test -race ./...

# Single package
go test -race ./internal/gcp/... -run TestAggregateBottlenecks

# Vet
go vet ./...
```

### Pull request checks

The repository CI validates every pull request with:

- the race-enabled Go test suite and coverage floor
- `go vet`, a production binary build, and the IAM setup-script tests
- golangci-lint
- a complete build of the repository `Dockerfile`
- GoReleaser configuration validation
- reachable-vulnerability and secret scans
- CodeQL analysis for Go and GitHub Actions

Routine Go dependency updates are grouped by Dependabot. `github.com/mark3labs/mcp-go` is excluded from that group so protocol, environment-routing, and masking compatibility can be reviewed in an isolated pull request.

---

## Smoke Testing

```bash
# Verify tools/list works
echo '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}' \
  | GCP_PROJECT_ID=my-project go run ./cmd/aura-tracker-gcp
```

---

## README Hygiene

Update `README.md` whenever you:
- Add, remove, or rename a tool (update the count, Tools table, architecture diagram, Project Layout, and example prompts)
- Change environment variables, prerequisites, or architecture

Keep the GitHub wiki synchronized as part of the same change:

- Mirror every registered tool input name from `mcp.WithString`, `mcp.WithNumber`, `mcp.WithBoolean`, `mcp.WithArray`, or `mcp.WithObject` in that tool's parameter table.
- Update [[Module Reference|Module-Reference]], [[MCP Resources Reference|MCP-Resources-Reference]], and the counts on [[Home]] when the catalog changes.
- Add new pages to `_Sidebar.md` and verify every internal wiki link and anchor.
- Recheck installation commands, feature defaults, IAM requirements, privacy boundaries, and pricing links against the current release behavior.
- Run `git diff --check`, the Go tests, and a `tools/list` smoke test before release.

Stage README changes in the same code commit that required them. The wiki has its own Git repository, so publish its matching documentation commit at the same time.
