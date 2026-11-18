# Security & Safety

> For a high-level overview of what's safe by default with no configuration, see [[Safety & Cost Safeguards|Safety-and-Cost-Safeguards]]. This page covers technical implementation details: mutation confirmation, the human-approval boundary, PII scrubbing, rate limits, and IAM roles.

Aura Tracker GCP uses a server-enforced preview/confirmation protocol. With the default safety configuration, no mutation reaches GCP without a valid plan and a second confirmation call. The server does not independently attest that a distinct human made that call; clients and deployment policy are responsible for mandatory human approval.

## SSE Caller Authentication

SSE has two independent identities:

- **Caller identity:** a Google Accounts-issued ID token sent as an `Authorization: Bearer` header and validated for signature, canonical issuer, expiry, audience, and subject.
- **GCP identity:** Application Default Credentials or a service account used by the server for Google Cloud API calls.

`MCP_AUTH_MODE=required` is the default. An optional `MCP_AUTH_ALLOWED_EMAILS` allowlist requires a verified email claim and rejects callers outside the list. Session capabilities are signed and bound to the immutable issuer/subject plus audience. Authorization and mutation-plan ownership use issuer/subject rather than mutable email; email remains a human-readable audit label.

Authentication can be disabled only for a loopback `MCP_BASE_URL`; in that mode the listener binds to `127.0.0.1`. Any non-loopback base URL must use HTTPS. Tokens in query parameters are never accepted. SSE sessions and streams are process-local: use one instance unless routing is session-affine for the full stream. Bearer-authenticated SSE targets clients that can set `Authorization`; native cross-origin `EventSource` is not supported. See [[Configure Your Environment|Configure-Your-Environment#enabling-authenticated-sse-mode]].

---

## Mutation Operations

Two default tools can change GCP state, and a third opt-in tool can write recommendation rows to BigQuery:

| Tool | What it changes |
|------|----------------|
| `gcp_gke_scale_deployment` | GKE node pool size |
| `gcp_cloudrun_update_traffic` | Cloud Run traffic split percentages |
| `gcp_export_recommendations_to_bq` | BigQuery table creation and recommendation-row inserts; registered only when explicitly enabled |

All registered mutations are protected by a **two-step confirmation flow** enforced at the server level. The protocol prevents a direct one-call write, binds execution to previewed parameters, and rejects invalid plans. It does not prevent an autonomous client from making both calls.

---

## Two-Step Confirmation Flow

```
Step 1 — Preview
─────────────────────────────────────────────────
  LLM calls tool with dry_run=true
        ↓
  Server performs read-only discovery and previews the change (no write API call)
  Returns: plan_id, human-readable description, expires_in=10min
        ↓
  MCP client may present the preview to a human or policy engine

Step 2 — Execute (valid confirmation call required)
─────────────────────────────────────────────────
  LLM calls tool with confirm_plan_id=<plan_id>
        ↓
  Server rejects expired, in-use, or previously consumed plans,
  then leases the valid plan
  Re-checks mutation-relevant state for drift
  Executes the mutation against GCP
  Consumes the plan after success; releases it for retry after an API failure
  Logs confirmation at WARN level with full audit context
```

```mermaid
sequenceDiagram
    actor User
    participant LLM as LLM / MCP client
    participant Server as Aura Tracker GCP
    participant GCP as GCP APIs

    User->>LLM: "Scale prod-pool to 5 nodes"
    LLM->>Server: tool call, dry_run=true
    Server->>GCP: read current state (no write)
    GCP-->>Server: current node count / etag
    Server-->>LLM: preview + plan_id (expires in 10 min)
    LLM-->>User: show preview, ask for approval
    alt User approves within 10 minutes
        User->>LLM: "Yes, go ahead"
        LLM->>Server: tool call, confirm_plan_id=<plan_id>
        Server->>Server: check owner, lease plan, re-check state
        Server->>GCP: execute stored request
        GCP-->>Server: result
        Server-->>LLM: result (plan consumed)
    else User declines or plan expires
        Note over Server: plan is never executed
    end
```

**Key safety properties:**

- Plans expire after **10 minutes**. A stale `plan_id` is rejected with an actionable error message.
- Each `plan_id` is **single-use after successful execution** and is leased during execution, preventing concurrent replay. A failed GCP call releases the lease so the same approved operation can be retried before expiry.
- Execution uses the parameters stored during preview, not replacement values supplied at confirmation time.
- GKE node count and Cloud Run etag are checked again before execution. If relevant state changed after preview, confirmation is rejected and a new preview is required.
- Under authenticated SSE, plans are scoped to the validated issuer/subject and MCP session. A refreshed token for that identity can confirm even if its email changed; a different identity or session cannot.
- Plans also carry their mutation kind, so a valid plan ID from one operation cannot be consumed by another operation.
- Both dry-run and confirmation are logged. Logs include actor, correlation ID, project, target, and before/after details.
- `SAFETY_ENABLED=false` is limited to local stdio development. The server refuses it with SSE.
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

Prefer a dataset-level `roles/bigquery.dataViewer` grant in production. Full setup and limitations are documented in [[Cost Reasoning|Cost-Reasoning]].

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
| Executes mutations without a confirmed `plan_id` | The `SafetyDecorator` in `internal/safety/decorator.go` enforces this at the port boundary |
| Lets a configured environment operate on another project | Project IDs, GCP URNs, and project-bearing resource paths are validated before adapter calls; bucket ownership is verified for Storage/IAM reads |
| Initializes unused GCP clients | Only clients needed for your enabled `--modules` set are instantiated, reducing startup work, memory use, and request surface; module selection does not narrow the ADC OAuth scope |
| Accepts anonymous public SSE traffic by default | Google ID-token authentication is required; unauthenticated mode is loopback-only |
