# Module: Architecture Graph

**Module flag:** `archgraph`
**Enabled by default:** yes

---

## Overview

The Architecture Graph module exports a comprehensive, project-wide resource graph across the supported resource domains: serverless services, GKE workloads, networking, data stores, supply chain, IAM service-account inventory, and observability nodes. Dependency edges are inferred from resource configuration, Kubernetes selectors, Cloud Trace, and Istio/ASM telemetry.

IAM service accounts are collected as nodes, but the production collector does not currently fetch resource IAM policies for graph-edge inference. The export therefore does not claim permission-derived workload-to-resource relationships. VPC Flow Logs are likewise not a supported edge source.

This module can return either the complete structured graph or an automatically scoped Mermaid, Graphviz, or SVG diagram. Use it to visualize systems, perform root-cause analysis, map compliance boundaries, or identify configuration drift.

> For a faster, event-driven-only graph, see [[Serverless Graph]].
>
> For diagram formats, production scoping, parameters, and examples, see [[Automatic Architecture Diagrams|Automatic-Architecture-Diagrams]].

---

## Enable This Module

```bash
GCP_PROJECT_ID=my-project ./aura-tracker-gcp --modules archgraph
```

---

## Required GCP APIs

The Architecture Graph calls all service APIs. Enable the APIs for the resources you have:

```bash
gcloud services enable run.googleapis.com container.googleapis.com \
  compute.googleapis.com cloudfunctions.googleapis.com \
  pubsub.googleapis.com sqladmin.googleapis.com bigquery.googleapis.com \
  spanner.googleapis.com alloydb.googleapis.com firestore.googleapis.com \
  redis.googleapis.com monitoring.googleapis.com cloudtrace.googleapis.com \
  artifactregistry.googleapis.com cloudbuild.googleapis.com \
  cloudresourcemanager.googleapis.com iam.googleapis.com
```

---

## Required IAM Permissions

A superset of all module roles. At minimum:

```
roles/run.viewer
roles/container.viewer
roles/compute.networkViewer
roles/cloudfunctions.viewer
roles/pubsub.viewer
roles/monitoring.viewer
roles/cloudtrace.user
roles/iam.securityReviewer
roles/artifactregistry.reader
roles/cloudbuild.builds.viewer
```

---

## Tools

### `gcp_export_architecture_graph`

Exports the full project architecture graph in three parallel batches.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `regions` | no | Unique array of regions to include |
| `include_external` | no | Include inferred endpoints outside the project (default: `false`) |
| `max_depth` | no | Relationship depth from each component entrypoint, 0–100; `0` is unlimited |
| `max_nodes` | no | Hard cap from 0–10,000; `0` is unlimited |
| `lookback_hours` | no | Trace and mesh evidence window, 1–720 hours (default: 168) |
| `include_flow_logs` | no | Also infer `network_flow` edges between GKE workloads from VPC Flow Logs (default: `false`). See [VPC Flow Log edges](#vpc-flow-log-edges) |

**Execution:**

| Batch | What it discovers |
|-------|------------------|
| Batch 1 (bounded parallel listers) | Cloud Run, Cloud Functions, GKE clusters, Pub/Sub, Cloud SQL, BigQuery, Spanner, AlloyDB, Firestore, Memorystore, Artifact Registry, Cloud Build, Service Directory, Load Balancers, VPCs, Eventarc, Scheduler, Workflows, Tasks, Service Accounts |
| Batch 2 (per-cluster bounded parallel) | GKE Deployments, StatefulSets, DaemonSets, Jobs, CronJobs, Services, Ingresses and HTTPRoutes |
| Batch 3 (observability) | Cloud Trace span dependency edges, Istio/ASM mesh telemetry edges, and VPC Flow Log connections when `include_flow_logs=true` |

**Edge inference:**

| Evidence source | Edge type |
|----------------|-----------|
| K8s Service selectors → workload labels, scoped to cluster and namespace | `exposes` |
| Pub/Sub push subscription endpoint matches service URL | `subscribes_to` |
| Compute backend and NEG configuration | `routes_to` / `load_balanced_by` |
| Container image and build-trigger configuration | `stored_in` / `built_by` |
| Cloud Trace parent/child spans | `trace_calls` |
| Istio/ASM telemetry | `mesh_calls` |
| VPC Flow Logs between GKE workloads (opt-in) | `network_flow` |

**Returns:** JSON graph with nodes (URN, kind, name, region, labels, image, service account), typed directed edges (with evidence type and confidence), and hierarchical groups (project → region → network → cluster/namespace).

**Correctness and resilience:** Names are resolved only when a match is unique within the available cluster/location/namespace provenance; ambiguous trace or mesh names are skipped instead of being connected arbitrarily. Region and cluster fan-out is bounded, paginated APIs are exhausted, collector failures are returned in `errors`, and nodes/edges/groups are deterministic. `max_nodes` truncation rebuilds edges and groups so every reference still points to a returned node.

#### VPC Flow Log edges

With `include_flow_logs=true`, Aura reads the project's `compute.googleapis.com/vpc_flows` log entries in which GKE annotated the source pod's workload and the destination's workload or Service. It aggregates them per source, destination, port and protocol and adds a `network_flow` edge from the source workload to the destination Service (or workload when no single Service selects it).

- **Bounded sample:** the newest 5,000 records from the last 24 hours (or `lookback_hours` if shorter), at most 500 distinct connections. A truncated sample, or no matching records at all, is reported in `errors`.
- **Low confidence:** 0.45, rising to 0.60 as a connection reaches 50 records. Packets prove that two workloads talk, not which call they make, so these edges stay below the diagram's default `min_confidence` of 0.65. Edge metadata carries `port`, `protocol`, `flow_records` and `bytes`.
- **Same safety rules:** both ends must resolve to exactly one node in the same cluster, location and namespace; ambiguous, unknown and self connections are skipped.
- **Requirements:** VPC Flow Logs enabled on the GKE node subnets (GKE adds the workload details) and Logs Viewer (`roles/logging.viewer`), which the `archgraph` setup already grants. Flows to VMs, Cloud SQL and other non-GKE endpoints are not mapped.

Results are cached for 5 minutes by project, normalized region set, lookback window, and whether flow logs were included. Concurrent identical cold requests share one collection. Presentation options such as `include_external`, depth, and node cap are applied to an immutable cached superset, preventing one caller's filtered view from contaminating another. Large projects may take 40–60 seconds on the first call; adjust `GRAPH_TIMEOUT_SECONDS` if needed.

### `gcp_generate_architecture_diagram`

Discovers the architecture graph and renders a deterministic Mermaid, Graphviz DOT, or SVG diagram. It defaults to production scope, inferred from `env`, `environment`, or `stage` labels and exact `prod`/`production` GKE namespaces. If production cannot be identified safely, it returns `needs_scope` rather than falling back to the whole project.

The tool is read-only. It supports region filters, relationship depth, node caps, confidence thresholds, external endpoints, layout direction, and grouping by region, cluster, or namespace. See [[Automatic Architecture Diagrams|Automatic-Architecture-Diagrams]] for the complete parameter and output reference.

---

## Prompt Examples

**Full export**
> "Export the full architecture graph for project my-project."

**Architecture diagram**
> "Show my production architecture for project my-project."

**Graphviz diagram**
> "Show my production architecture as Graphviz, grouped by region."

**Whole-project SVG**
> "Generate an SVG diagram of the whole project."

**Supply chain traceability**
> "Which container images in project my-project were built by Cloud Build and from which Artifact Registry repositories are they pulled?"

**Drift detection**
> "Compare the K8s service selector configuration with the actual traffic patterns from Cloud Trace for GKE cluster `prod-cluster` in project my-project."

**Compliance mapping**
> "Map all service accounts in project my-project to the Cloud Run services and GKE workloads they are assigned to."

---

## Related Modules

| Module flag | Why you'd combine it |
|---|---|
| `serverlessgraph` | Faster event-driven-only graph |
| `topology` | Deeper single-service dependency detail |
| `coverage` | Layer observability completeness onto the graph |
| `aura` | Layer health scores onto the graph nodes |
