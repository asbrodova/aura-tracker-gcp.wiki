# Safety & Cost Safeguards

> **Safe by default.** No configuration required to be protected.

This page covers what you get *out of the box*, before touching any environment variables or flags. A developer running the server for the first time with zero configuration gets all three of these guarantees.

---

## No Unexpected Bills

**Short answer:** chargeable BigQuery cost analysis is disabled until you explicitly opt in. Other tools call GCP services under their normal quotas and pricing.

The default tools use standard GCP APIs such as Cloud Run, GKE, Pub/Sub, and Monitoring. Calls are equivalent to those made through the Cloud Console or `gcloud` and remain subject to each service's quota and pricing.

Cloud Recommender adds efficiency signals to Aura Scores. Most recommendations currently have no additional charge; premium recommendation types can be billed separately, and quotas depend on your support level. Runtime integration is enabled by default when the project API and IAM access are available. Check the current [Recommender pricing](https://cloud.google.com/recommender/pricing) and disable it explicitly when you do not want those calls:

```bash
# Disable Cloud Recommender calls
RECOMMENDER_ENABLED=false GCP_PROJECT_ID=my-project ./aura-tracker-gcp
```

To configure the API and viewer role for a new or existing service account:

```bash
PROJECT_ID=my-project RECOMMENDER_ENABLED=true bash scripts/setup-iam.sh
```

The default `MODULES=all` setup includes Aura and therefore enables `recommender.googleapis.com` and grants `roles/recommender.viewer`; `RECOMMENDER_ENABLED=true` forces that capability into a restricted setup. The runtime flag controls whether Aura Tracker calls it. Successful results are cached for 12 hours. When quota is exhausted, valid cache hits remain available and uncached calls stop until their per-recommender retry deadline instead of retrying in a loop.

Cost reasoning is the other chargeable path, and it is **disabled by default**. It runs only after you explicitly set `COST_REASONING_ENABLED=true` and configure a detailed billing export. Every BigQuery statement is dry-run first and rejected above `COST_QUERY_MAX_BYTES`; execution uses the same bytes-billed ceiling. See [[Cost Reasoning|Cost-Reasoning#Query-and-Cost-Safeguards]].

### Rate Limiting as a Cost Ceiling

Every underlying GCP HTTP/gRPC request is throttled at the shared transport boundary—including internal pages, retries, polls, and Kubernetes requests—so one high-fan-out tool cannot bypass the ceiling.

| Limit | Value |
|-------|-------|
| Sustained rate | 10 requests/second |
| Burst capacity | 20 requests |
| Per-call timeout | 30 seconds |

These limits are enforced regardless of how fast the LLM sends tool calls.

---

## Read-Only by Default

Summary for newcomers: [[Read-Only by Default|Read-Only-by-Default]].

**All 71 tools registered by default are pure reads.** The optional `gcp_cost_explain` tool is also read-only. The tools below change GCP state; they are registered only when the server runs with `MUTATIONS_ENABLED=true` (the BigQuery export also needs its own opt-in):

| Tool | What it changes |
|------|----------------|
| `gcp_gke_scale_deployment` | GKE node pool size |
| `gcp_cloudrun_update_traffic` | Cloud Run traffic split percentages |
| `gcp_export_recommendations_to_bq` *(opt-in)* | BigQuery table creation and active-recommendation inserts |

Without `MUTATIONS_ENABLED=true` these tools do not exist on the server, their write permissions are left out of `gcp_iam_test_permissions`, and the safety layer refuses any mutation as a second line of defence. With it, every change still needs your approval in the MCP client (see below).

### Additional Read-Only Guarantees

- **Secret Manager:** only secret and version metadata (names, state, timestamps, rotation, expiry, and references) is returned. Secret payloads are never fetched.
- **Security posture:** audits run in memory, cache reports for five minutes, log counts rather than finding evidence, and never apply remediation automatically. Ancestor and cluster failures reduce granular coverage instead of being reported as secure.
- **GKE Workloads:** literal values are withheld, secret and ConfigMap references expose names only, and arbitrary annotation values never serialize.
- **Drift detection:** Secret Manager payloads are never read. Cloud Run environment values, GKE literal environment values, and withheld GKE annotations are compared through private one-way fingerprints whose reported difference values are always `[REDACTED]`.
- **Bounded destinations:** Aura itself calls configured Google Cloud service endpoints. Your AI client and model provider receive tool results according to that client's configuration and privacy policy.
- **No durable Aura result store:** results can be held briefly in bounded process-memory caches but Aura does not write tool results to durable server storage. This does not control retention by your AI client, model provider, terminal, or surrounding platform.

---

## User Approval for Mutations

With `SAFETY_ENABLED=true`, every mutation listed above runs only after **you** approve it in your MCP client. The server asks you directly through an MCP elicitation prompt; the model can request and preview a change but cannot approve it.

```
1 — Request and preview (read-only GCP discovery; no write call)
──────────────────────────────────────────────────────
  You ask the LLM: "Scale the api-gateway node pool to 5 nodes"
        ↓
  LLM calls the tool
        ↓
  Server reads current state and stores a plan
  (10-minute expiry, bound to this caller and session, single use)
        ↓
  Server asks the MCP client to show you an approval prompt

2 — Your decision (in the client, not in the chat)
──────────────────────────────────────────────────────
  "Resize node pool api-gateway from 3 to 5 nodes per zone?"  [Approve] [Decline]
        ↓
  Approve: server leases the plan, re-checks current state,
           executes the stored request, consumes the plan,
           and logs the execution with full audit context
  Decline, cancel, or no answer within 10 minutes: nothing changes
```

**Key safety properties of this flow:**

- The model cannot confirm: `confirm_plan_id` is not part of any tool schema and is refused if sent. `dry_run=true` only previews.
- Plans expire after **10 minutes**, are leased while executing, and are **single-use after success**, so concurrent or completed replay is rejected. A failed API call releases the plan for a bounded retry before expiry.
- Execution uses the exact request stored by the preview.
- If GKE node count or Cloud Run etag changed after the preview, execution stops and the change must be requested again.
- Plans are bound to the caller identity and MCP session, and to their mutation kind.
- If the client cannot show approval prompts (no elicitation support, or an older client over SSE), the change is refused, never executed silently.
- Preview and execution logs include actor, correlation ID, project, resource, and before/after state.
- If current state already matches desired state, the tool returns `no_change_needed: true` without asking or executing anything.

### Disabling the Confirmation Gate (Development Only)

```bash
SAFETY_ENABLED=false GCP_PROJECT_ID=my-project ./aura-tracker-gcp
```

The server logs a **WARNING** on startup when `SAFETY_ENABLED=false`. This override is accepted only with stdio; startup fails if it is combined with SSE. This supported override is another reason the protocol must not be described as an unconditional human-approval guarantee.

---

## Default Settings Summary

| Feature | Default | How to change |
|---------|---------|--------------|
| Cloud Recommender integration | ✅ Enabled when API/IAM are available | `RECOMMENDER_ENABLED=false`; review current recommendation-specific pricing |
| Mutation tools (node-pool scaling, traffic updates, export) | ❌ Disabled | `MUTATIONS_ENABLED=true` |
| Recommendation BigQuery export | ❌ Disabled | `RECOMMENDER_BQ_EXPORT_ENABLED=true` plus `MUTATIONS_ENABLED=true` |
| Cost reasoning (BigQuery queries) | ❌ Disabled | `COST_REASONING_ENABLED=true` plus billing-export configuration |
| PII / credential scrubbing | ❌ Disabled | `ANONYMIZE_ENABLED=true` |
| User approval for mutations | ✅ Enabled | `SAFETY_ENABLED=false` (local stdio only; changes run without a prompt) |
| SSE caller authentication | ✅ Required | May be disabled only for a loopback endpoint |
| Secret Manager value reads | ❌ Never | Not configurable |

---

## IAM Least Privilege

Run the server with a dedicated service account that has only the roles it needs — not `roles/owner` or `roles/editor`.

See [[Security and Safety|Security-and-Safety#Least-Privilege-IAM-Guide]] for the complete role list. The idempotent `scripts/setup-iam.sh` command creates the service account when missing and reconciles requested roles when it already exists.

**Quick check:** ask the LLM to verify your permissions before relying on the server:

```
Test my IAM permissions for project my-project
```

This calls `gcp_iam_test_permissions`. The `gcp://{project}/iam/my-permissions` resource tests the active module/resource capability set rather than permissions for disabled tools.

---

## What Aura Tracker GCP Never Does

| Never | Why |
|-------|-----|
| Reads Secret Manager values | Only secret metadata (name, labels, create time) is fetched |
| Persists tool results in server storage | Results may use short-lived bounded in-memory caches, but are not written to durable server storage |
| Executes mutations without your approval | Mutation tools ask you through MCP elicitation; `internal/safety/decorator.go` executes only the stored, approved plan |
| Accepts anonymous public SSE traffic | ID-token authentication is required for every non-loopback deployment |
| Initializes unused GCP clients | Only clients needed for enabled `--modules` are instantiated |
| Allows cross-environment project escape | Project IDs and resource paths are validated against the selected configured environment |

---

## Next Steps

- **Enable PII scrubbing** for additional data protection → [[Security and Safety|Security-and-Safety#PII-Scrubbing-Anonymization-Engine]]
- **Select only the modules you need** to reduce LLM token overhead → [[Getting Started|Getting-Started#why-module-selection-matters]]
- **Configure environment variables** → [[Configure Your Environment|Configure-Your-Environment]]
