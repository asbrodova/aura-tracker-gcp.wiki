# Module: GKE Mesh

**Module flag:** `gke_mesh`
**Enabled by default:** yes

---

## Overview

The GKE Mesh module surfaces service-to-service traffic topology from Istio or Anthos Service Mesh (ASM) telemetry. It infers edges between services based on actual observed traffic rather than configuration intent.

---

## Enable This Module

```bash
GCP_PROJECT_ID=my-project ./aura-tracker-gcp --modules gke_mesh
```

---

## Required GCP APIs

```bash
gcloud services enable monitoring.googleapis.com logging.googleapis.com
```

---

## Required IAM Permissions

| Role | Tools that need it |
|------|--------------------|
| `roles/monitoring.viewer` | Istio telemetry metrics |
| `roles/logging.viewer` | Location-scoped `istio-proxy` log fallback |

---

## Tools

### `gcp_gke_get_mesh_topology`

Returns service-to-service traffic edges inferred from Istio/ASM telemetry metrics.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `location` | yes | Region or zone of the GKE cluster |
| `cluster_name` | yes | Cluster name |
| `namespace` | no | Filter to a specific namespace |
| `lookback_hours` | no | Lookback window from 1–168 hours (default: 24); invalid negative/oversized values are rejected rather than clamped |

**Returns:** Directed edges between services (`source → destination`) and normalized requests per minute. The Istio query uses documented workload/service label keys and filters both cluster name and location. Aligned request-rate samples are averaged before conversion to requests/minute; the log fallback divides observed request count by the actual lookback duration. Services with no traffic are omitted.

**Note:** Requires Istio or ASM telemetry in Cloud Monitoring. If metrics are absent, Aura Tracker attempts location-scoped `istio-proxy` log inference and reports warnings/backend choice; an empty edge set does not silently imply that no dependencies exist.

---

## Prompt Examples

**Traffic map**
> "Show me the service-to-service traffic topology for cluster `prod-cluster` in `us-central1` over the last hour."

**Error path tracing**
> "Which services in the `checkout` namespace of `prod-cluster` are receiving error responses from their upstream dependencies?"

**Latency hotspot**
> "Which service-to-service calls in `prod-cluster` have P99 latency above 500ms?"

---

## Related Modules

| Module flag | Why you'd combine it |
|---|---|
| `gke_workloads` | Match traffic edges to Kubernetes workload specs |
| `archgraph` | Include mesh topology in the full project architecture graph |
| `monitoring` | Fetch raw Istio metrics by metric descriptor |
