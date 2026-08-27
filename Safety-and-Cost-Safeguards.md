# Safety & Cost Safeguards

> **Safe by default.** No configuration required to be protected.

This page covers what you get *out of the box*, before touching any environment variables or flags. A developer running the server for the first time with zero configuration gets all three of these guarantees.

---

## No Unexpected Bills

**Short answer:** chargeable BigQuery cost analysis is disabled until you explicitly opt in. Other tools call GCP services under their normal quotas and pricing.

The 73 default tools use standard GCP APIs such as Cloud Run, GKE, Pub/Sub, and Monitoring. Calls are equivalent to those made through the Cloud Console or `gcloud` and remain subject to each service's quota and pricing.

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

**71 of the 73 default tools are pure reads.** The optional `gcp_cost_explain` tool is also read-only. Two default tools can change GCP state; an additional BigQuery export mutation can be registered explicitly:

| Tool | What it changes |
|------|----------------|
| `gcp_gke_scale_deployment` | GKE node pool size |
| `gcp_cloudrun_update_traffic` | Cloud Run traffic split percentages |
| `gcp_export_recommendations_to_bq` *(opt-in)* | BigQuery table creation and active-recommendation inserts |

Every registered mutation requires the same server-enforced two-call protocol before executing (see below). A client may put a human approval UI between those calls, but the server cannot independently verify that a distinct human approved the confirmation.

### Additional Read-Only Guarantees

- **Secret Manager:** only secret and version metadata (names, state, timestamps, rotation, expiry, and references) is returned. Secret payloads are never fetched.
- **Security posture:** audits run in memory, cache reports for five minutes, log counts rather than finding evidence, and never apply remediation automatically. Ancestor and cluster failures reduce granular coverage instead of being reported as secure.
- **GKE Workloads:** literal values are withheld, secret and ConfigMap references expose names only, and arbitrary annotation values never serialize.
- **Drift detection:** Secret Manager payloads are never read. Cloud Run environment values, GKE literal environment values, and withheld GKE annotations are compared through private one-way fingerprints whose reported difference values are always `[REDACTED]`.
- **Bounded destinations:** Aura itself calls configured Google Cloud service endpoints. Your AI client and model provider receive tool results according to that client's configuration and privacy policy.
- **No durable Aura result store:** results can be held briefly in bounded process-memory caches but Aura does not write tool results to durable server storage. This does not control retention by your AI client, model provider, terminal, or surrounding platform.

---

## Two-Step Mutation Confirmation

With `SAFETY_ENABLED=true`, every mutation listed above is protected by a two-step confirmation protocol enforced at the server boundary. A write cannot execute without a matching, unexpired `plan_id`, but the server does **not** prove that the second call came from a distinct human. Mandatory human-in-the-loop approval therefore depends on the MCP client, an external approval service, or deployment policy.

```
Step 1 — Preview (read-only GCP discovery; no write call)
──────────────────────────────────────────────────────
  You ask the LLM: "Scale the api-gateway node pool to 5 nodes"
        ↓
  LLM calls tool with dry_run=true
        ↓
  Server generates a plan: what would change, current state vs. desired
  Returns: plan_id + human-readable preview + 10-minute expiry
        ↓
  MCP client may present the preview to a human or policy engine

Step 2 — Execute (valid confirmation call required)
──────────────────────────────────────────────────────
  You say: "Yes, proceed"
        ↓
  LLM calls tool with confirm_plan_id=<plan_id>
        ↓
  Server validates: plan exists, belongs to this caller/session,
                    is not expired, and is not already in use
  Re-checks current mutation state for drift
  Executes the mutation against GCP
  Consumes the plan only after success
  Logs the confirmation with full audit context
```

**Key safety properties of this flow:**

- Plans expire after **10 minutes**. A stale `plan_id` is rejected.
- Each `plan_id` is leased while executing and **single-use after success**, so concurrent or completed replay is rejected. A failed API call releases it for a bounded retry before expiry.
- Execution uses the exact request stored by the preview. Confirmation-time replacement parameters are ignored.
- If GKE node count or Cloud Run etag changed after preview, execution stops and requires a fresh plan.
- Authenticated SSE binds plans to the immutable token issuer/subject and MCP session. Plan kind is also checked, so one mutation cannot consume another mutation's plan ID.
- Dry-run and confirmation logs include actor, correlation ID, project, resource, and before/after state.
- If current state already matches desired state, the tool returns `no_change_needed: true` without executing anything.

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
| Recommendation BigQuery export | ❌ Disabled | `RECOMMENDER_BQ_EXPORT_ENABLED=true` |
| Cost reasoning (BigQuery queries) | ❌ Disabled | `COST_REASONING_ENABLED=true` plus billing-export configuration |
| PII / credential scrubbing | ❌ Disabled | `ANONYMIZE_ENABLED=true` |
| Two-step mutation protocol | ✅ Enabled | `SAFETY_ENABLED=false` (local stdio only) |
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
| Executes mutations without a confirmed `plan_id` | Enforced at the port boundary in `internal/safety/decorator.go` |
| Accepts anonymous public SSE traffic | ID-token authentication is required for every non-loopback deployment |
| Initializes unused GCP clients | Only clients needed for enabled `--modules` are instantiated |
| Allows cross-environment project escape | Project IDs and resource paths are validated against the selected configured environment |

---

## Next Steps

- **Enable PII scrubbing** for additional data protection → [[Security and Safety|Security-and-Safety#PII-Scrubbing-Anonymization-Engine]]
- **Select only the modules you need** to reduce LLM token overhead → [[Getting Started|Getting-Started#why-module-selection-matters]]
- **Configure environment variables** → [[Configure Your Environment|Configure-Your-Environment]]
