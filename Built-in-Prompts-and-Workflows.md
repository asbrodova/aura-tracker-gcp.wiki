# Built-in Prompts & Workflows

Aura Tracker GCP ships three **MCP Prompt Templates** — structured multi-step workflows that guide the LLM through common operational tasks. Unlike tools (which return raw data), prompts chain multiple tool calls into a coherent analysis with a narrative conclusion.

Invoke a prompt by name in your LLM host:

> *"Run the audit-security-posture prompt for project my-project"*

or, if the host exposes a prompt picker, select it from the list.

---

## `audit-security-posture`

**Purpose:** Surface IAM and network security vulnerabilities in a GCP project with severity-ranked findings and remediation commands.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | yes | GCP project to audit |
| `focus` | no | `iam`, `network`, or `all` (default: `all`) |

**What the LLM does:**

1. Reads `gcp://{project}/iam/my-permissions` to check the server's own permissions and note any audit gaps.
2. Calls `gcp_iam_test_permissions` to inspect IAM bindings — flags primitive Owner/Editor roles on non-admin principals, service accounts with excessive scope, and `allUsers`/`allAuthenticatedUsers` bindings.
3. Calls `gcp_cloudrun_list_services` across all regions — flags services with ingress set to `all` (publicly reachable without IAP).
4. Synthesizes a structured report:

```
CRITICAL  Public + unauthenticated exposure; primitive Owner/Editor on external identities
HIGH      Public ingress without IAP; overly broad service account roles
MEDIUM    Missing resource labels; unused service accounts; no org policy constraints
```

Each finding includes the affected resource, risk description, and the exact `gcloud` or Terraform remediation.

**Prompt example:**
> "Audit the security posture of project my-project, focusing only on IAM."

---

## `optimize-bigquery-costs`

**Purpose:** Analyse BigQuery table schemas and slot usage to produce a prioritised list of cost-saving recommendations.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | yes | GCP project |
| `dataset_id` | no | Specific dataset to analyse; analyses top 5 largest tables across all datasets if omitted |

**What the LLM does:**

1. Discovers datasets via `gcp://{project}/bigquery/datasets`.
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
> "Optimize BigQuery costs for project my-project, focusing on the `analytics` dataset."

---

## `incident-response-helper`

**Purpose:** Invoke the bounded incident correlation engine once, then present its ranked hypotheses, evidence, timeline, investigations, and coverage gaps without executing a mutation.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | yes | GCP project |
| `service_name` | no | Cloud Run service name; production-labelled services are inferred when omitted |
| `region` | no | Region; discovered when omitted |
| `environment` | no | Environment label to infer (default: `production`) |

**What the LLM does:**

1. Calls `gcp_incident_diagnose` exactly once with a 60-minute active window, 240-minute baseline, and optional platform health enabled.
2. If the tool returns `needs_scope`, shows the safely discovered candidates instead of guessing.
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
> "Use incident-response-helper: production is failing in project my-project."
