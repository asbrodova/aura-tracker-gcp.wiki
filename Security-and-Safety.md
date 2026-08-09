# Security & Safety

> For a high-level overview of what's safe by default with no configuration, see [[Safety & Cost Safeguards|Safety-and-Cost-Safeguards]]. This page covers technical implementation details: HITL flow, PII scrubbing, rate limits, and IAM roles.

Aura Tracker GCP is designed on the principle that **the LLM proposes, you approve**. No mutation reaches GCP without an explicit human confirmation step.

---

## Human-in-the-Loop Mutations

Two tools can change GCP state:

| Tool | What it changes |
|------|----------------|
| `gcp_gke_scale_deployment` | GKE node pool size |
| `gcp_cloudrun_update_traffic` | Cloud Run traffic split percentages |

Both are protected by a **two-step confirmation flow** enforced at the server level — the LLM cannot bypass it.

---

## Two-Step Confirmation Flow

```
Step 1 — Preview
─────────────────────────────────────────────────
  LLM calls tool with dry_run=true
        ↓
  Server previews the change (no GCP API call made)
  Returns: plan_id, human-readable description, expires_in=10min
        ↓
  LLM presents the preview to YOU
        ↓
  ★ YOU decide: approve or reject ★

Step 2 — Execute (only after your explicit approval)
─────────────────────────────────────────────────
  LLM calls tool with confirm_plan_id=<plan_id>
        ↓
  Server validates the plan (not expired, not already used)
  Atomically consumes the plan (single-use)
  Executes the mutation against GCP
  Logs confirmation at WARN level with full audit context
```

> **Diagram suggestion:** A UML sequence diagram with four actors: User, LLM, Aura Tracker GCP Server, GCP APIs. Show Step 1 ending at the User with a decision diamond, and Step 2 only proceeding if the user says "yes". Highlight the 10-minute TTL expiry window.

**Key safety properties:**

- Plans expire after **10 minutes**. A stale `plan_id` is rejected with an actionable error message.
- Each `plan_id` is **single-use** — atomically consumed on confirmation, preventing replay attacks.
- Both dry-run and confirmation are logged. Log entries include project, resource, previous state, and requested change.
- `SAFETY_ENABLED=false` disables the confirmation gate. Use only in development environments — the server logs a WARNING on startup when this flag is set.

---

## Project Alias Privacy

A configured environment alias is an always-on privacy boundary, independent of the PII anonymization engine. Users may select the environment by alias (case-insensitively) or by its configured GCP project ID, but Aura Tracker replaces that project ID with the alias in outbound MCP/chat data.

The replacement covers successful and error results, structured content, built-in prompts, MCP resource content and generated URIs, server instructions, initialization metadata, and generated architecture diagrams. Opaque binary content is withheld when it cannot be inspected and safely rewritten. This prevents the server from echoing an aliased project ID into a screen-shared chat.

This boundary applies to data emitted by Aura Tracker, not text the user already entered. If a user types a real project ID, that original message remains visible in the chat history. Local process and infrastructure logs may also contain the actual ID for operational diagnostics, so protect access to those logs separately.

For a single environment without an alias, the project ID can be returned. Set `ANONYMIZE_PROJECT_ID=true` to mask that unaliased ID, or configure an alias for the stronger environment-aware behavior. See [[Configure Your Environment|Configure-Your-Environment#environments-aliases-and-defaults]].

---

## PII Scrubbing (Anonymization Engine)

The anonymization engine runs as **middleware on every tool result**, applied before the LLM sees the output. It is **off by default**.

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

Every GCP API call is throttled at the server boundary, not the tool level. The LLM cannot generate more API traffic than these limits allow.

| Limit | Value |
|-------|-------|
| Rate limit | 10 requests/second |
| Burst capacity | 20 requests |
| Per-call timeout | 30 seconds |
| Fan-out budget | 30 seconds shared across parallel goroutines (e.g., `gcp_gke_get_cluster_bottlenecks`) |

These protect your GCP quota and prevent runaway costs from a looping agent.

---

## Least-Privilege IAM Guide

Aura Tracker GCP needs **read permissions** for almost all tools. Only the two mutation tools need write access.

### Read-Only Role Set

```
roles/container.viewer            # GKE clusters, node pools
roles/run.viewer                  # Cloud Run services, jobs
roles/pubsub.viewer               # Pub/Sub topics, subscriptions
roles/logging.viewer              # Cloud Logging
roles/monitoring.viewer           # Cloud Monitoring, Cloud Trace
roles/iam.securityReviewer        # IAM bindings, policy reads
roles/storage.objectViewer        # Cloud Storage buckets and objects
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
PROJECT_ID=my-project RECOMMENDER_ENABLED=true bash scripts/setup-iam.sh
PROJECT_ID=my-project SERVICE_HEALTH_ENABLED=true bash scripts/setup-iam.sh
PROJECT_ID=my-project SECURITY_AUDIT_ENABLED=true bash scripts/setup-iam.sh
PROJECT_ID=my-project COST_REASONING_ENABLED=true BILLING_EXPORT_DATASET=cloud_billing bash scripts/setup-iam.sh
PROJECT_ID=my-project MUTATION_ROLES=true bash scripts/setup-iam.sh
```

The Recommender and Service Health flags enable their respective APIs and grant their viewer roles. Security audit setup enables the read-only project/fleet APIs and roles; complete ancestor IAM/deny coverage additionally requires `SECURITY_AUDIT_ORGANIZATION_ID`, while Kubernetes evidence requires the read-only RBAC template. Cost reasoning enables BigQuery and Cloud Asset Inventory and reconciles its read-only cross-project roles. The mutation flag grants only the opt-in mutation roles. These are additive setup switches; false or omitted flags do not disable APIs or revoke previously granted roles.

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

### Verify Effective Permissions

Before relying on the server, run:

```
"Test my IAM permissions for project my-project"
```

This calls `gcp_iam_test_permissions`, which returns a per-permission `allowed: true/false` result for every relevant GCP API the server needs.

**Best practice:** Create a dedicated service account with only the roles listed above. Never run this server with `roles/owner` or `roles/editor`.

---

## What Aura Tracker GCP Never Does

| Never | Why |
|-------|-----|
| Reads Secret Manager values | Only secret metadata (name, labels, create time) is fetched |
| Stores data externally | Results flow directly from GCP to your LLM; nothing is persisted outside your environment |
| Executes mutations without a confirmed `plan_id` | The `SafetyDecorator` in `internal/safety/decorator.go` enforces this at the port boundary |
| Initializes unused GCP clients | Only clients needed for your enabled `--modules` set are instantiated, minimizing the OAuth token scope |
| Contacts any endpoint outside GCP APIs | The server makes no outbound calls except to GCP service endpoints |
