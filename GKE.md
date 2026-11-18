# Module: GKE

**Module flag:** `gke`
**Enabled by default:** yes

---

## Overview

The GKE module provides cluster-level visibility and node pool management. Use it to inventory clusters, inspect node pool configuration, diagnose CPU/memory/error bottlenecks, and — with explicit confirmation — resize a node pool.

For Kubernetes workload-level visibility (Deployments, StatefulSets, Services, Ingresses), see [[GKE Workloads]].

---

## Enable This Module

```bash
GCP_PROJECT_ID=my-project ./aura-tracker-gcp --modules gke
```

---

## Required GCP APIs

```bash
gcloud services enable container.googleapis.com monitoring.googleapis.com logging.googleapis.com
```

| API | Used by |
|-----|---------|
| `container.googleapis.com` | All GKE tools |
| `monitoring.googleapis.com` | `gcp_gke_get_cluster_bottlenecks` (CPU/memory metrics) |
| `logging.googleapis.com` | `gcp_gke_get_cluster_bottlenecks` (error log signals) |

---

## Required IAM Permissions

| Role | Tools that need it |
|------|--------------------|
| `roles/container.viewer` | All read-only tools |
| `roles/monitoring.viewer` | `gcp_gke_get_cluster_bottlenecks` |
| `roles/logging.viewer` | `gcp_gke_get_cluster_bottlenecks` |
| `roles/container.nodePoolAdmin` | `gcp_gke_scale_deployment` (mutation) |

---

## Tools

### `gcp_gke_list_clusters`

Lists GKE clusters in the project.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `location` | yes | Region, zone, or `-` for all locations |

**Returns:** Cluster name, location, Kubernetes version, node pool count, endpoint, status, labels.

---

### `gcp_gke_get_cluster_details`

Gets full configuration for a single GKE cluster.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `location` | yes | Region or zone |
| `cluster_name` | yes | Cluster name |

**Returns:** Node pools (name, machine type, node count, autoscaling config), network, subnetwork, addons, workload identity, release channel, control plane endpoint, labels.

---

### `gcp_gke_get_cluster_bottlenecks`

Identifies CPU, memory, and error-rate bottlenecks across all node pools in a cluster. Fans out 4 parallel metric/log queries within a shared 30-second timeout budget.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `location` | yes | Region or zone |
| `cluster_name` | yes | Cluster name |
| `lookback_minutes` | no | Metrics and logs window from 1–1,440 minutes (default: 30) |

**Returns:** Per-node-pool CPU utilization, memory utilization, pod restart rate, and recent error signals. Bottlenecks are ranked by severity.

---

### `gcp_gke_scale_deployment`

Resizes a GKE node pool. **Mutation — requires two-step confirmation.**

> Note: Despite its name, this tool resizes **node pools** via the GKE management API; the name is kept for compatibility with existing clients. It does not change Kubernetes Deployment replica counts. Use `kubectl scale` for that; Deployment scaling is not implemented in this server.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `location` | yes | Region or zone |
| `cluster_name` | yes | Cluster name |
| `node_pool_name` | yes | Node pool name |
| `node_count` | yes | Desired node count |
| `dry_run` | no | `true` → preview only (Step 1) |
| `confirm_plan_id` | no | Plan ID from dry-run (Step 2) |

**Returns (dry_run=true):** Current and requested count, description, `plan_id`, and `expires_in`. If the requested count already matches, `no_change_needed: true` is returned and no plan is created.

**Returns (confirmed):** Previous count, requested count, node pool name, and the submitted GKE `operation_name`.

Confirmation re-reads the node pool and compares its current count with the preview. If it changed in the meantime, the request is rejected and must be previewed again.

See [[Security and Safety#Two-Step Confirmation Flow]].

---

## Prompt Examples

**Inventory**
> "List all GKE clusters in project my-project and their Kubernetes versions."

**Bottleneck diagnosis**
> "Which node pools in the `prod-cluster` cluster in `us-central1` are under CPU pressure?"

**Autoscaling audit**
> "Which GKE clusters in project my-project do not have autoscaling enabled on any node pool?"

**Node pool resize (safe two-step)**
> "I need to scale the `general-pool` node pool in `prod-cluster` (us-central1) from 3 to 5 nodes. Show me a preview first."

---

## Related Modules

| Module flag | Why you'd combine it |
|---|---|
| `gke_workloads` | List Kubernetes Deployments, StatefulSets, Services, Ingresses |
| `gke_mesh` | Inspect Istio/ASM service-to-service traffic topology |
| `monitoring` | Fetch raw CPU/memory metrics for cluster nodes |
| `aura` | Get composite health/efficiency score for GKE clusters |
| `security` | Audit cluster/node identity configuration and enrich it with Kubernetes KSA/GSA mappings |
