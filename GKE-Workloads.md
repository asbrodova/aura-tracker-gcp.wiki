# Module: GKE Workloads

**Module flag:** `gke_workloads`
**Enabled by default:** yes

---

## Overview

The GKE Workloads module provides Kubernetes workload-level visibility: Deployments, StatefulSets, DaemonSets, CronJobs, Jobs, Services, Ingresses (including Gateway API HTTPRoutes), and NetworkPolicies. All tools are read-only.

For cluster-level management (node pools, bottlenecks, node pool resize), see [[GKE]].

---

## Enable This Module

```bash
GCP_PROJECT_ID=my-project ./aura-tracker-gcp --modules gke_workloads
```

---

## Required GCP APIs

```bash
gcloud services enable container.googleapis.com
```

---

## Required IAM Permissions

| Role | Tools that need it |
|------|--------------------|
| `roles/container.viewer` | All tools in this module |

---

## Tools

### `gcp_gke_list_workloads`

Lists all workloads (Deployments, StatefulSets, DaemonSets, CronJobs, Jobs) across namespaces in a cluster.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `location` | yes | Region or zone |
| `cluster_name` | yes | Cluster name |
| `namespace` | no | Filter to a specific namespace |
| `kind` | no | `Deployment`, `StatefulSet`, `DaemonSet`, `CronJob`, or `Job`; unsupported values are rejected before cluster access |
| `page_size` | no | Total result cap, default 500 and maximum 1,000 |
| `page_token` | no | Opaque token returned by the previous page |

**Returns:** Workload name, canonical kind, namespace, replicas, primary image, service account, service-account-token automount override, secret references, `next_page_token`, and `truncated`. Pagination continues across workload kinds without exposing native Kubernetes continuation tokens.

---

### `gcp_gke_get_workload_details`

Gets full specification for a single workload.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `location` | yes | Region or zone |
| `cluster_name` | yes | Cluster name |
| `namespace` | yes | Kubernetes namespace |
| `kind` | yes | `Deployment`, `StatefulSet`, `DaemonSet`, `CronJob`, or `Job`; list-result constants such as `gke_deployment` are also accepted |
| `name` | yes | Workload name |

**Returns:** Secret-safe container specs, environment-variable source metadata, requests/limits, node selector, tolerations, service account, allowlisted boolean annotations, and `annotations_omitted`. Literal environment values and arbitrary annotation values never serialize. Private fingerprints allow drift detection to notice value changes without exposing values or hashes.

---

### `gcp_gke_list_services`

Lists Kubernetes Services across namespaces.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `location` | yes | Region or zone |
| `cluster_name` | yes | Cluster name |
| `namespace` | no | Filter to a specific namespace |

**Returns:** Service name, namespace, type (ClusterIP/NodePort/LoadBalancer), selector, ports, external/load-balancer addresses, source ranges, load-balancer class, traffic policy, internal/external indicator, NEG annotations, and `truncated`. Kubernetes continuation tokens are followed until completion or the 1,000-item public safety cap.

---

### `gcp_gke_list_ingresses`

Lists Ingress resources and Gateway API HTTPRoutes.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `location` | yes | Region or zone |
| `cluster_name` | yes | Cluster name |
| `namespace` | no | Filter to a specific namespace |

**Returns:** Ingress or HTTPRoute name, namespace, hosts, TLS/plaintext configuration, routing rules, load-balancer addresses, ingress class, default backend, parent Gateways, and `truncated`. Native continuation tokens are followed until the public safety cap.

---

### `gcp_gke_list_network_policies`

Lists NetworkPolicy resources controlling pod-to-pod traffic.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `location` | yes | Region or zone |
| `cluster_name` | yes | Cluster name |
| `namespace` | no | Filter to a specific namespace |

**Returns:** Policy name, namespace, pod selector, ingress rules (from pods/namespaces/IP blocks), egress rules, and `truncated`. Native continuation tokens are followed until the public safety cap.

---

## Prompt Examples

**Workload inventory**
> "List all Deployments in the `prod-cluster` cluster in `us-central1` for project my-project."

**Image audit**
> "Which workloads in `prod-cluster` are running images with the tag `latest` instead of a pinned digest?"

**Resource limits check**
> "Which Deployments in namespace `backend` of `prod-cluster` do not have CPU and memory limits set?"

**Service account audit**
> "List all workloads in `prod-cluster` that use the default service account instead of a dedicated one."

**Network policy gap**
> "Which namespaces in `prod-cluster` have no NetworkPolicy defined (all traffic allowed by default)?"

---

## Related Modules

| Module flag | Why you'd combine it |
|---|---|
| `gke` | Cluster-level details, node pools, bottleneck analysis |
| `gke_mesh` | Service-to-service traffic topology via Istio/ASM |
| `networking` | NEGs and load balancers fronting GKE Services |
| `iam` | Service account bindings for workload identity |

## Security Posture Integration

The `security` module reuses these Kubernetes resources in a bounded project-wide collector. For every cluster it:

1. Tries the direct Kubernetes API and, in `auto` mode, falls back to Connect Gateway.
2. Classifies external `LoadBalancer`/`externalIP` Services, Ingresses, Gateways, and HTTPRoutes.
3. Correlates Service selectors and route backends with workload KSAs.
4. Inventories Kubernetes ServiceAccounts and the workloads that use them.
5. Resolves direct KSA principals, namespace grants, annotated GSAs, impersonation bindings, and GSA roles—including cross-project targets when readable.

Each access path, resource kind, cluster, and target GSA has its own coverage unit. Private or RBAC-denied clusters therefore lower coverage instead of disappearing. The required read-only ClusterRole and Connect Gateway setup are documented in [[Project Security Posture|Security-Posture#Required-APIs-and-IAM]].
