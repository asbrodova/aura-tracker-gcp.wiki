# Module: Aura Score

**Module flag:** `aura`
**Enabled by default:** yes

---

## Overview

The Aura Score module computes a composite health and efficiency score (0–100) for Cloud Run services, Cloud SQL instances, BigQuery datasets, GKE clusters, and Cloud Storage buckets. It surfaces the most actionable issues first, sorted worst-to-best.

**Score bands:**

| Score | Band | Meaning |
|-------|------|---------|
| 80–100 | 🟢 Green | Healthy and efficient |
| 50–79 | 🟡 Yellow | Degraded or over-provisioned |
| 0–49 | 🔴 Red | Action required |

`coverage_status` is separate from the score band:

| Coverage | Meaning |
|----------|---------|
| `complete` | Every expected core signal was observed |
| `partial` | The score uses only observed signals; warnings list what is missing |
| `unavailable` | No expected signal was observed. The response band is `unavailable` and the UI shows `⚪ N/A`; this is neither healthy nor critical |

Missing telemetry is never substituted with a numeric zero. Labels and reasons are generated only from observed signals, so an unavailable CPU, slot, or control-plane metric cannot create a false idle or error diagnosis.

---

## Enable This Module

```bash
GCP_PROJECT_ID=my-project ./aura-tracker-gcp --modules aura
```

Cloud Recommender efficiency signals are enabled at runtime by default, but that runtime default does not enable the Google Cloud API or grant IAM access. Configure both for a new or existing service account in every configured project:

```bash
PROJECT_ID=my-project RECOMMENDER_ENABLED=true bash scripts/setup-iam.sh
```

To run Aura Score without Recommender calls:

```bash
RECOMMENDER_ENABLED=false GCP_PROJECT_ID=my-project ./aura-tracker-gcp --modules aura
```

---

## Required GCP APIs

```bash
gcloud services enable monitoring.googleapis.com container.googleapis.com \
  run.googleapis.com sqladmin.googleapis.com bigquery.googleapis.com
```

The default setup module set includes Aura, so `scripts/setup-iam.sh` enables Recommender and grants its viewer role in the `PROJECT_ID` passed to that invocation. `RECOMMENDER_ENABLED=true` can force the same setup when `MODULES` is restricted. For multiple environments, repeat the API setup for each real project ID and grant the same Aura runtime identity `roles/recommender.viewer` in each project. The manual API equivalent is:
```bash
gcloud services enable recommender.googleapis.com --project=your-dev-project-id
gcloud services enable recommender.googleapis.com --project=your-preprod-project-id
```

---

## Required IAM Permissions

| Role | Tools that need it |
|------|--------------------|
| `roles/monitoring.viewer` | Metrics for all resource types |
| `roles/container.viewer` | GKE control plane health |
| `roles/run.viewer` | Cloud Run service metadata |
| `roles/cloudsql.viewer` | Cloud SQL instance metadata |
| `roles/bigquery.metadataViewer` | BigQuery dataset/job metadata |
| `roles/recommender.viewer` | Cloud Recommender when runtime integration is enabled (the default) |

---

## Score Computation

### Health Score (60% of total)

| Resource | Signals and weights |
|---------|---------------------|
| **Cloud Run** | Error rate 50% + CPU utilization 30% + P99 latency 20% |
| **Cloud SQL** | CPU utilization 40% + Memory utilization 30% + Disk utilization 30% |
| **BigQuery** | Job failure rate 60% + Slot utilization 20% + Storage bytes 20% |
| **GKE** | Node CPU 35% + Node memory 35% + Pod restart rate 20% + Control plane health 10% |

Cloud Run error rate and BigQuery job failure rate are ratios. When the total request/job count is positive but the error-only series is absent, Aura treats the numerator as a valid zero. A missing or zero denominator keeps the ratio unavailable.

### Efficiency Score (40% of total)

- Derived from utilization metrics
- **Override:** If Cloud Recommender API is enabled, GCP's own cost recommendations replace the metric-based estimate
- Idle resources score **20**; over-provisioned resources score **45**; well-sized resources score higher

### Caching

Scores are cached in-process for **5 minutes** per resource. Successful Recommender results have a separate **12-hour** cache. A valid Recommender cache hit is served before quota state is checked, so previously collected efficiency evidence remains available while uncached calls are blocked.

Quota state is process-local and scoped per recommender ID. A REST/gRPC quota response opens a gate until the server-provided retry time when available; otherwise minute/rate limits wait one minute, daily limits resume at the next midnight in `America/Los_Angeles`, and unknown windows use a bounded backoff. The response includes `recommender_retry_at` and a human-readable note while the score continues from remaining telemetry. The five-minute score cache is shortened/bypassed at that deadline so a stale degraded result does not hide recovery.

---

## Tools

### `gcp_get_aura_score`

Computes the Aura Score for a single resource.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `resource_kind` | yes | `cloud_run`, `cloud_sql`, `bigquery`, `gke`, or `gcs` |
| `region` | yes | Resource region |
| `resource_name` | yes | Resource name |

**Returns:** Score (0–100), band (green/yellow/red), health score, efficiency score, per-signal availability, coverage status/counts, warnings, actionable reasons (e.g. "CPU at 2% — consider min-instances=0"), and Recommender recommendations (if enabled). Quota-degraded reports include `recommender_note` and RFC3339 `recommender_retry_at`. When coverage is unavailable, treat the score fields as placeholders and use the `⚪ N/A` display and coverage fields.

---

### `gcp_project_aura_summary`

Scores all Cloud Run services, Cloud SQL instances, BigQuery datasets, and GKE clusters in the project. Returns results sorted worst-first.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `region` | no | Limit Cloud Run and GKE discovery to one region or zone |

**Returns:** Scored resources sorted worst-first, followed by unavailable resources. Unavailable rows render as `⚪ N/A` and are counted separately instead of inflating the critical count. `truncated` and `warnings` are returned when the bounded project inventory cannot cover every resource. When different recommenders have different quota windows, the project-level warning reports the latest known deadline—the time by which full currently known Recommender coverage should return.

Project summaries are intentionally capped at 100 resources and use the longer bounded graph-operation timeout, because every resource fans out into several metric reads. Narrow large projects with `region` and review `truncated`/`warnings` before treating the result as complete.

---

### `gcp_gke_get_aura_score`

Performs a fresh GKE-specific deep dive, including node-pool autoscaling and version-drift evidence.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `location` | yes | Cluster region or zone |
| `cluster_name` | yes | GKE cluster name |

**Returns:** Aura Score and coverage fields plus CPU, memory, pod-restart, control-plane, release-channel version drift, and per-node-pool autoscaling evidence. Unlike the generic score, this deep-dive result is not served from the five-minute Aura cache.

---

### `gcp_gcs_get_aura_score`

Scores one Cloud Storage bucket for security posture and cost efficiency.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `bucket_name` | yes | Cloud Storage bucket name |

**Returns:** Aura Score fields, `security_posture` (`COMPLIANT`, `AT_RISK`, or `CRITICAL`), Public Access Prevention, Uniform Bucket-Level Access, versioning, lifecycle-rule count, storage class, and actionable reasons.

---

## Prompt Examples

**Project health dashboard**
> "Give me an Aura Score summary for project my-project — sorted by worst score first."

**Red resource investigation**
> "Which resources in project my-project have a red Aura Score? What's the top issue for each one?"

**Cost optimization**
> "Which Cloud Run services in project my-project have an efficiency score below 50 — are any over-provisioned or idle?"

**GKE health**
> "What is the Aura Score for the `prod-cluster` GKE cluster in `us-central1`, and what's causing any degradation?"

**Bucket posture**
> "Check the Aura Score for bucket `customer-exports` and explain its security and lifecycle gaps."

---

## Related Modules

| Module flag | Why you'd combine it |
|---|---|
| `cloudrun` | Drill into the service details behind a low score |
| `monitoring` | Fetch the raw metrics that drive the Aura Score |
| `gke` | Get cluster and node pool details for GKE scores |
| `coverage` | Combine health score with observability completeness |
| `cost` | Explain the historical spend behind current efficiency signals |
