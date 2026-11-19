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

Resizes a GKE node pool. **Mutation — registered only with `MUTATIONS_ENABLED=true`, and runs only after you approve it in your MCP client.**

> Note: Despite its name, this tool resizes **node pools** via the GKE management API; the name is kept for compatibility with existing clients. It does not change Kubernetes Deployment replica counts. Use `kubectl scale` for that; Deployment scaling is not implemented in this server.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `location` | yes | Region or zone |
| `cluster_name` | yes | Cluster name |
| `node_pool_name` | yes | Node pool name |
| `node_count` | yes | Desired node count **per zone** (GKE applies it to every zone of the pool) |
| `dry_run` | no | `true` → preview only: never asks for approval and never executes |

**Flow:** the server previews the change, then asks you to approve it in the MCP client ("Resize node pool `pool` … from 3 to 5 nodes per zone across 3 zones (9 → 15 nodes in total)?"). Nothing changes unless you accept. If the requested count already matches, `no_change_needed: true` is returned without a prompt.

**Returns:** previous and requested per-zone count, `zones`, `current_total_nodes`, `zone_sizes` (current size per zone), `size_source`, `autoscaling_enabled`, `warnings`, and after approval the submitted GKE `operation_name`.

The current size is read from the pool's managed instance groups when the Compute Engine client is enabled (`size_source: instance_groups`). Otherwise the preview falls back to the size the pool was created with (`size_source: initial_node_count`) and warns that it may be out of date. The preview also warns when the cluster autoscaler manages the pool (it may change the size again) and when zones currently differ in size.

On approval the server re-reads the pool and compares its per-zone count with the preview. If it changed in the meantime, the change is refused and must be requested again.

See [[Security and Safety#User Approval Flow]].

---

## Prompt Examples

**Inventory**
> "List all GKE clusters in project my-project and their Kubernetes versions."

**Bottleneck diagnosis**
> "Which node pools in the `prod-cluster` cluster in `us-central1` are under CPU pressure?"

**Autoscaling audit**
> "Which GKE clusters in project my-project do not have autoscaling enabled on any node pool?"

**Node pool resize (approved in your client)**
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
