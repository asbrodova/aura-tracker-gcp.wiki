# Built-in Prompts & Workflows

Aura Tracker GCP can expose three **MCP Prompt Templates**—structured workflows that guide the LLM through common operational tasks. Unlike tools, prompts define how to invoke and present a capability; a prompt may orchestrate several data sources or call one deterministic analysis tool. Registration follows module dependencies: `audit-security-posture` requires `security`, `optimize-bigquery-costs` requires `monitoring`, and `incident-response-helper` requires `incident`. With `--modules=none`, none of these workflows is advertised.

Invoke a prompt by name in your LLM host:

> *"Run the audit-security-posture prompt for prod"*

or, if the host exposes a prompt picker, select it from the list.

The `project_id` selector accepts an environment alias (case-insensitively) or its configured GCP project ID. It can be omitted to use the default environment. If the selected environment has an alias, generated prompt text and results use only that alias.

---

## `audit-security-posture`

**Purpose:** Run the deterministic project security auditor and present its severity-ranked findings, score, recommendations, and coverage gaps without inventing evidence.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `focus` | no | `iam`, `network`, or `all` (default: `all`) |

**What the LLM does:**

1. Calls `gcp_project_security_audit` exactly once with the selected environment.
2. Preserves the tool's deterministic score, severity, evidence, and confidence instead of reclassifying findings.
3. Presents every severity section, prioritized remediation, and any partial or failed coverage explicitly:

```
Score      0–100 when IAM and at least 60% of weighted coverage succeeded; otherwise unscored
CRITICAL   Immediate compromise or broad public exposure
HIGH       Exploitable access, credentials, network, or workload-identity weakness
MEDIUM     Material hardening gap
LOW        Hygiene or defense-in-depth issue
Coverage   Complete, partial, skipped, and failed collectors
```

The underlying tool audits inherited organization/folder/project IAM and deny policies, service accounts and keys, Secret Manager metadata, public Cloud Run/Functions and GKE endpoints, effective classic and policy firewalls, KSA/GSA Workload Identity mappings, and available Active Assist recommendations. Time-bounded accepted-risk suppressions remain visible after the active findings. It never reads secret payloads and never mutates project state. See [[Security Posture|Security-Posture]] for scoring, per-scope coverage, Kubernetes access, and permissions.

**Prompt example:**
> "Audit the security posture of prod, focusing only on IAM."

Natural requests do not need to match the prompt name exactly. Phrases such as *"I need a project audit"*, *"Is my GCP setup secure?"*, and *"Give me a security score"* route to the same audit tool when the `security` module is enabled.

---

## `optimize-bigquery-costs`

**Purpose:** Analyse BigQuery table schemas and slot usage to produce a prioritised list of cost-saving recommendations.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `dataset_id` | no | Specific dataset to analyse; analyses top 5 largest tables across all datasets if omitted |

**What the LLM does:**

1. Discovers datasets via `gcp://{project}/bigquery/datasets`, where `{project}` is the selected environment name.
2. Reads table lists and schemas for the largest tables.
3. Fetches 7-day slot usage via `gcp_monitoring_get_metrics` (`bigquery.googleapis.com/slots/allocated_for_project`).
4. Produces recommendations for each table:
   - **Partitioning:** suggests partition column and expiration (90 days for logs, 365 for analytics, 730 for compliance)
   - **Clustering:** identifies columns likely used in `WHERE`/`GROUP BY`
   - **Table expiration:** flags `_tmp`, `_staging`, `_bak`, `_raw` tables for short TTL
   - **Slot rightsizing:** if peak usage < 50% of allocated slots, recommends on-demand or reduced flat-rate
   - **Materialized views:** detects aggregate column patterns that suggest repeated full-table scans

Returns a table ranked by **estimated monthly savings (highest first)**.

This workflow optimizes BigQuery workloads. It does not explain historical spend across the whole project; use [[Cost Reasoning]] for project-wide billing changes, new and idle resources, and unexpected traffic.

**Prompt example:**
> "Optimize BigQuery costs for dev, focusing on the `analytics` dataset."

---

## `incident-response-helper`

**Purpose:** Invoke the bounded incident correlation engine once, then present its ranked hypotheses, evidence, timeline, investigations, and coverage gaps without executing a mutation.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `resource_type` | no | `cloud_run_service` (default), `cloud_function`, or `gke_workload` |
| `service_name` | no | Cloud Run service, function, or GKE workload name; for Cloud Run, production-labelled services are inferred when omitted |
| `region` | no | Region; discovered when omitted. The cluster location for a GKE workload |
| `cluster_name` | GKE only | GKE cluster |
| `namespace` | no | Kubernetes namespace for a GKE workload (default: `default`) |
| `workload_kind` | no | `Deployment` (default), `StatefulSet`, or `DaemonSet` |
| `environment` | no | Workload label to infer (default: `production`); separate from the project environment selector |

**What the LLM does:**

1. Calls `gcp_incident_diagnose` exactly once with a 60-minute active window, 240-minute baseline, and optional platform health enabled.
2. If the tool returns `needs_scope`, shows the safely discovered candidates instead of guessing. For a function or GKE workload with missing required arguments, it asks for them first.
3. Produces an incident report preserving the tool's scoring and uncertainty:

```
Status          CRITICAL | DEGRADED | HEALTHY | INCONCLUSIVE | NEEDS_SCOPE
Possible causes Ranked likelihood score and band for each hypothesis
Evidence        Supporting and contradicting signals
Timeline        Deployments, changes, and symptom onset
Investigation   Priority-ordered read-only next checks
Coverage        Completed, partial, and skipped collectors
```

**Prompt example:**
> "Use incident-response-helper: production is failing on prod."
