# Security & Safety

> For a high-level overview of what's safe by default with no configuration, see [[Safety & Cost Safeguards|Safety-and-Cost-Safeguards]]. This page covers technical implementation details: the read-only default, user approval for changes, PII scrubbing, rate limits, and IAM roles.

Aura Tracker GCP is read-only by default: tools that change resources are registered only with `MUTATIONS_ENABLED=true` (see [[Read-Only by Default|Read-Only-by-Default]]). When they are enabled, every change is previewed by the server and runs only after the user approves it in the MCP client's own prompt; the model cannot approve a change itself. See [User Approval Flow](#user-approval-flow).

## SSE Caller Authentication

SSE has two independent identities:

- **Caller identity:** a Google Accounts-issued ID token sent as an `Authorization: Bearer` header and validated for signature, canonical issuer, expiry, audience, and subject.
- **GCP identity:** Application Default Credentials or a service account used by the server for Google Cloud API calls.

`MCP_AUTH_MODE=required` is the default. An optional `MCP_AUTH_ALLOWED_EMAILS` allowlist requires a verified email claim and rejects callers outside the list. Session capabilities are signed and bound to the immutable issuer/subject plus audience. Authorization and mutation-plan ownership use issuer/subject rather than mutable email; email remains a human-readable audit label.

Authentication can be disabled only for a loopback `MCP_BASE_URL`; in that mode the listener binds to `127.0.0.1`. Any non-loopback base URL must use HTTPS. Tokens in query parameters are never accepted. SSE sessions and streams are process-local: use one instance unless routing is session-affine for the full stream. Bearer-authenticated SSE targets clients that can set `Authorization`; native cross-origin `EventSource` is not supported. See [[Configure Your Environment|Configure-Your-Environment#enabling-authenticated-sse-mode]].

---

## Mutation Operations

The server is **read-only by default**. Three tools can change state, and they are registered only when the server runs with `MUTATIONS_ENABLED=true` (the BigQuery export also needs `RECOMMENDER_BQ_EXPORT_ENABLED=true`):

| Tool | What it changes |
|------|----------------|
| `gcp_gke_scale_deployment` | GKE node pool size |
| `gcp_cloudrun_update_traffic` | Cloud Run traffic split percentages |
| `gcp_export_recommendations_to_bq` | BigQuery table creation and recommendation-row inserts; registered only when explicitly enabled |

Without the switch they do not exist on the server, and the safety layer refuses mutations as a second line of defence. When enabled, mutations run **only after the user approves them in the MCP client**. The model can ask for a change and preview it, but it cannot confirm the change itself: approval comes from the person, through an MCP elicitation prompt the client shows them.

---

## User Approval Flow

```mermaid
sequenceDiagram
    actor User
    participant LLM as LLM
    participant Client as MCP client
    participant Server as Aura Tracker GCP
    participant GCP as GCP APIs

    User->>LLM: "Scale prod-pool to 5 nodes"
    LLM->>Client: tool call
    Client->>Server: tools/call
    Server->>GCP: read current state (no write)
    GCP-->>Server: current node count / etag
    Server->>Server: store plan (10 min, this caller and session, single use)
    Server-->>Client: approval prompt (plan ID as opaque state)
    Client-->>User: "Resize node pool prod-pool from 3 to 5 nodes per zone?" [Approve] [Decline]
    alt User approves within 10 minutes
        User->>Client: Approve
        Client->>Server: same call + answer + plan state
        Server->>Server: check owner, lease plan, re-check state
        Server->>GCP: execute stored request
        GCP-->>Server: result
        Server-->>LLM: result (plan consumed)
    else User declines, cancels, or the plan expires
        Server-->>LLM: "the user did not approve; nothing was modified"
    end
```

Clients on MCP protocol 2026-07-28 or later receive an `input_required` result and retry the call with the user's answer. For older clients the server sends a standard `elicitation/create` request during the call. Either way the prompt goes to the person, not to the model.

**Key safety properties:**

- The model cannot confirm: `confirm_plan_id` is not part of any tool schema, and the server refuses it if the model sends it. `dry_run=true` only previews; it never prompts and never executes.
- Only an explicit **accept** executes. Decline, cancel, a missing answer, or `approve: false` leaves everything unchanged.
- Plans expire after **10 minutes** and are **single-use after successful execution**. They are leased during execution, preventing concurrent replay. A failed GCP call releases the lease so the same approved operation can be retried before expiry.
- Execution uses the parameters stored during preview, not values sent with the answer.
- GKE node count and Cloud Run etag are checked again before execution. If relevant state changed after the preview, the approval is rejected and the change must be requested again.
- Plans are scoped to the caller identity and MCP session. A plan ID echoed back from another session, or made up, is refused.
- Plans also carry their mutation kind, so a valid plan ID from one operation cannot be consumed by another operation.
- The approval prompt passes through the project-ID masker, so it shows environment aliases, never aliased project IDs.
- **Fail closed:** if the client did not declare elicitation support, or the transport cannot deliver the prompt (mcp-go's SSE transport cannot send server-initiated requests to clients older than protocol 2026-07-28), the change is refused with an explanation.
- Previews and approved executions are logged with actor, correlation ID, project, target, and before/after details.
- `SAFETY_ENABLED=false` is limited to local stdio development: changes run without a prompt. The server refuses it with SSE.
- Requiring a distinct human is a client/deployment control. Use a client approval UI, separate approver identity, or external policy gate when that requirement is mandatory.

---

## Project Alias Privacy

A configured environment alias is an always-on privacy boundary, independent of the PII anonymization engine. Users may select the environment by alias (case-insensitively) or by its configured GCP project ID, but Aura Tracker replaces that project ID with the alias in outbound MCP/chat data.

The replacement covers successful and error results, structured content, built-in prompts, MCP resource content and generated URIs, server instructions, initialization metadata, and generated architecture diagrams. Opaque binary content is withheld when it cannot be inspected and safely rewritten. This prevents the server from echoing an aliased project ID into a screen-shared chat.

This boundary applies to data emitted by Aura Tracker, not text the user already entered. If a user types a real project ID, that original message remains visible in the chat history. Local process and infrastructure logs may also contain the actual ID for operational diagnostics, so protect access to those logs separately.

For a single environment without an alias, the project ID can be returned. Set `ANONYMIZE_PROJECT_ID=true` to mask that unaliased ID, or configure an alias for the stronger environment-aware behavior. See [[Configure Your Environment|Configure-Your-Environment#environments-aliases-and-defaults]].

---

## PII Scrubbing (Anonymization Engine)

The anonymization engine is applied to successful tool results, structured content, errors, MCP resources, and prompts before output leaves the server. It traverses result metadata, annotations, resource links and URIs, prompt descriptions/metadata, embedded text resources, structured values, and JSON object keys. It is **off by default**.

### Enable

```bash
ANONYMIZE_ENABLED=true GCP_PROJECT_ID=my-project ./aura-tracker-gcp
```

### With a Config File

```bash
ANONYMIZE_ENABLED=true \
ANONYMIZE_CONFIG_PATH=/path/to/anonymize.yaml \
GCP_PROJECT_ID=my-project ./aura-tracker-gcp
```

### Built-in Detection Patterns

| Pattern name | What it matches |
|---|---|
| `internal_ip` | Private IPv4 ranges: `10.x`, `172.16-31.x`, `192.168.x` |
| `public_ip` | Any valid IPv4 address |
| `email` | Standard email format |
| `service_account` | GCP service accounts (`*@*.iam.gserviceaccount.com`) |
| `gcp_api_key` | GCP API keys (39-char `AIza…` prefix) |

Custom patterns can be appended via the `patterns:` list in your YAML config.

When DLP mode is enabled, the configured environment project—not caller-supplied cross-project input—is used for inspection. Oversized DLP content, DLP failures, structured serialization failures, unsupported MCP content, and post-scrub JSON-key collisions are fail-closed: Aura Tracker returns an error rather than leaking or ambiguously rewriting the original. Opaque image, audio, and blob content is withheld while anonymization is enabled. In `both` mode, local and DLP audit findings are merged.

Protocol requests are validated before dispatch. Errors for unknown tools, prompts, resources, and methods are generic and do not echo arbitrary caller-controlled identifiers, closing a pre-handler channel that normal output scrubbing cannot intercept.

### Stable Token Replacement

The same raw value always maps to the same token within a single tool call (e.g., the first matching email becomes `[EMAIL_1]`, the second `[EMAIL_2]`). This lets the LLM reason about correlations (same service account appears in two places) without ever seeing the actual value.

### Audit Mode

Set `audit_only: true` in the YAML config to see exactly which patterns would fire and on which JSON paths — without masking anything. Use this to tune your patterns safely before enabling real scrubbing.

```yaml
# anonymize.yaml
audit_only: true
patterns:
  - name: internal_project_id
    regex: "proj-[a-z0-9]{8}"
```

---

## Rate Limiting & Timeouts

Every underlying GCP HTTP/gRPC request is throttled at the shared transport boundary, including SDK pagination, retries, polling, nested collector reads, metadata-server lookups, Kubernetes API calls, and DLP inspection. The LLM cannot bypass the token bucket by selecting a tool that performs several pages internally.

| Limit | Value |
|-------|-------|
| Rate limit | 10 requests/second |
| Burst capacity | 20 requests |
| Per-call timeout | 30 seconds |
| Fan-out budget | 30 seconds shared across parallel goroutines (e.g., `gcp_gke_get_cluster_bottlenecks`) |

These protect your GCP quota and prevent runaway costs from a looping agent.

---

## Least-Privilege IAM Guide

Aura Tracker GCP needs **read permissions** for almost all tools. The two default mutations need write access; the optional recommendation export additionally needs dataset-scoped BigQuery write permissions.

### Read-Only Role Set

```
roles/container.viewer            # GKE clusters, node pools
roles/run.viewer                  # Cloud Run services, jobs
roles/pubsub.viewer               # Pub/Sub topics, subscriptions
roles/logging.viewer              # Cloud Logging
roles/monitoring.viewer           # Cloud Monitoring, Cloud Trace
roles/iam.securityReviewer        # IAM bindings, policy reads
roles/storage.objectViewer        # Cloud Storage buckets and objects
roles/storage.bucketViewer        # Cloud Storage bucket enumeration/metadata
roles/cloudsql.viewer             # Cloud SQL instances
roles/secretmanager.viewer        # Secret Manager metadata only
roles/cloudtasks.viewer           # Cloud Tasks queues
roles/cloudscheduler.viewer       # Cloud Scheduler jobs
roles/workflows.viewer            # Cloud Workflows
roles/eventarc.viewer             # Eventarc triggers
roles/vpcaccess.viewer            # Serverless VPC Access connectors
roles/servicehealth.viewer        # Optional incident platform-health correlation
roles/compute.networkViewer       # VPCs, subnets, load balancers
roles/artifactregistry.reader     # Artifact Registry repos and images
roles/cloudbuild.builds.viewer    # Cloud Build triggers
```

Use the idempotent team-admin setup to create or reconcile the service account. Optional flags work for both new and existing accounts:

```bash
PROJECT_ID=my-project bash scripts/setup-iam.sh
PROJECT_ID=my-project MODULES=cloudrun,monitoring bash scripts/setup-iam.sh
PROJECT_ID=my-project LOCAL_IMPERSONATION_PRINCIPAL=user:developer@example.com bash scripts/setup-iam.sh
PROJECT_ID=my-project RECOMMENDER_ENABLED=true bash scripts/setup-iam.sh
PROJECT_ID=my-project SERVICE_HEALTH_ENABLED=true bash scripts/setup-iam.sh
PROJECT_ID=my-project SECURITY_AUDIT_ENABLED=true bash scripts/setup-iam.sh
PROJECT_ID=my-project COST_REASONING_ENABLED=true BILLING_EXPORT_DATASET=cloud_billing bash scripts/setup-iam.sh
PROJECT_ID=aura-admin PROJECT_IDS=my-company-dev,my-company-prod bash scripts/setup-iam.sh
PROJECT_ID=my-project MUTATION_ROLES=true bash scripts/setup-iam.sh
```

The script derives APIs and read-only project roles from `MODULES` (`all` by default, matching server startup; `none` for resources only). It always includes the resource permissions and IAM Service Account Credentials API. `LOCAL_IMPERSONATION_PRINCIPAL` grants Token Creator on the Aura Tracker service account only, enabling keyless impersonated ADC. Recommender and Service Health flags force those capabilities into a restricted selection. Security audit setup adds distinct fleet/organization reconciliation; complete ancestor IAM/deny coverage additionally requires `SECURITY_AUDIT_ORGANIZATION_ID`, while Kubernetes evidence requires the read-only RBAC template. Cost reasoning reconciles its cross-project roles. The mutation flag grants only opt-in mutation roles. These switches are additive; false or omitted values do not disable APIs or revoke existing access.

### Additionally for Security Posture

| Scope | Role or control |
|---|---|
| Audited project | `roles/cloudasset.viewer`, `roles/iam.serviceAccountViewer`, `roles/secretmanager.viewer`, `roles/compute.viewer`, `roles/cloudfunctions.viewer` |
| Fleet host | `roles/gkehub.viewer`, `roles/gkehub.gatewayReader` |
| Organization, optional | `roles/iam.securityReviewer`, `roles/iam.denyReviewer`, `roles/browser` |
| Each cluster | `clusterrole/aura-security-auditor` from `deploy/security-audit-rbac.yaml.tmpl` |

These grants are read-only. Connect Gateway also needs its generated impersonation policy; see [[Project Security Posture|Security-Posture#Required-APIs-and-IAM]].

### Additionally for Cost Reasoning

| Scope | Role |
|---|---|
| Query project | `roles/bigquery.jobUser` |
| Billing-export dataset | `roles/bigquery.dataViewer` |
| Workload project | `roles/cloudasset.viewer` |
| Workload project | `roles/serviceusage.serviceUsageConsumer` |
| Workload project | `roles/monitoring.viewer` |
| Workload project | `roles/recommender.viewer` (optional idle findings) |

`scripts/setup-iam.sh` grants `roles/bigquery.dataViewer` on the billing-export dataset only. Full setup and limitations are documented in [[Cost Reasoning|Cost-Reasoning]].

### Additionally for Mutation Tools

```
roles/container.nodePoolAdmin     # gcp_gke_scale_deployment
roles/run.admin                   # gcp_cloudrun_update_traffic
```

For `gcp_export_recommendations_to_bq`, grant permission to list recommendations and create/insert tables in only the destination dataset. See [[Recommender BigQuery Export|Recommender-BigQuery-Export]].

### Verify Effective Permissions

Before relying on the server, run:

```
"Test my IAM permissions for project my-project"
```

This calls `gcp_iam_test_permissions`, which returns a per-permission `allowed: true/false` result. The always-on `gcp://{project}/iam/my-permissions` resource derives its tested set from the active modules plus the always-on resources, rather than claiming permissions for disabled tools.

**Best practice:** Create a dedicated service account with only the roles listed above. Never run this server with `roles/owner` or `roles/editor`.

---

## What Aura Tracker GCP Never Does

| Never | Why |
|-------|-----|
| Reads Secret Manager values | Only secret metadata (name, labels, create time) is fetched |
| Persists tool results in server storage | Results may be cached briefly in bounded process memory, but are not written to durable server storage |
| Executes mutations without the user's approval | Mutation tools ask the user through MCP elicitation (`internal/mcp/tools/approval.go`); the `SafetyDecorator` executes only the stored, approved plan |
| Lets a configured environment operate on another project | Project IDs, GCP URNs, and project-bearing resource paths are validated before adapter calls; bucket ownership is verified for Storage/IAM reads |
| Initializes unused GCP clients | Only clients needed for your enabled `--modules` set are instantiated, reducing startup work, memory use, and request surface; module selection does not narrow the ADC OAuth scope |
| Accepts anonymous public SSE traffic by default | Google ID-token authentication is required; unauthenticated mode is loopback-only |
