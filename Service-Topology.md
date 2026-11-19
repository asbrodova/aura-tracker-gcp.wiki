# Module: Service Topology

**Module flag:** `topology`
**Enabled by default:** yes

---

## Overview

The Service Topology module discovers direct dependencies of a single Cloud Run service. It infers relationships from service configuration (annotations, environment-variable names and typed references, VPC connector) and Pub/Sub subscription metadata—answering "what does this service depend on?" without requiring a full architecture graph.

For project-wide dependency mapping, see [[Architecture Graph]].

---

## Enable This Module

```bash
GCP_PROJECT_ID=my-project ./aura-tracker-gcp --modules topology
```

---

## Required GCP APIs

```bash
gcloud services enable run.googleapis.com pubsub.googleapis.com
```

---

## Required IAM Permissions

| Role | Tools that need it |
|------|--------------------|
| `roles/run.viewer` | Cloud Run service spec |
| `roles/pubsub.viewer` | Pub/Sub subscription discovery |

---

## Tools

### `gcp_get_service_topology`

Discovers dependencies for a single Cloud Run service.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `project` | no | **Deprecated** name for `project_id`, still accepted for older clients. If both are passed they must name the same project |
| `region` | yes | Region the service is deployed in |
| `service_name` | yes | Cloud Run service name |
| `depth` | no | `1` for direct dependencies only; `2` for deps-of-deps (default: `1`) |

**Inference sources:**

| Source | What it discovers |
|--------|------------------|
| `run.googleapis.com/cloudsql-instances` annotation | Cloud SQL instance dependencies |
| VPC connector annotation | VPC connectivity |
| Environment variables | Typed Pub/Sub/GCS/Secret references and the presence of database/cache endpoints; raw endpoint values are withheld |
| Secret Manager volume mounts | Secret dependencies |
| Pub/Sub push subscriptions | Topics this service receives messages from |

**Returns:** Dependency nodes (with kind, name, region), directed edges (including `has_subscription`, `pushes_to`, and `triggers`), confidence level, relationship summary, and warnings. Database/cache environment values never become node IDs or names; only a validated environment-variable name and a generic “value withheld” label remain. Pub/Sub push discovery scans at most 1,000 subscriptions and matches Cloud Run endpoints only at a URL boundary, so a service URL cannot match a different service whose hostname merely shares a prefix.

At `depth=2`, the collector follows only direct Pub/Sub neighbors: a directly referenced topic expands to its subscriptions and known Cloud Run push consumers, while a directly referenced subscription expands to its own topic/consumer without traversing unrelated sibling subscriptions. Cloud Run inventory truncation and unresolved push targets appear as warnings.

---

## Prompt Examples

**Dependency map**
> "Show me what the `payments-api` Cloud Run service in `us-central1` depends on."

**Database connectivity**
> "Which Cloud SQL instances does `payments-api` connect to, and how (private IP via VPC connector or public IP)?"

**Secrets inventory**
> "Which Secret Manager secrets does `auth-service` in `us-central1` reference?"

**Depth-2 map**
> "Show me the full 2-level dependency graph for `api-gateway` in project my-project — what does it depend on, and what do those dependencies depend on?"

---

## Related Modules

| Module flag | Why you'd combine it |
|---|---|
| `cloudrun` | Get service details alongside its dependency map |
| `pubsub` | Inspect the Pub/Sub topics discovered in the topology |
| `cloudsql` | Get details of the Cloud SQL instances in the topology |
| `secretmanager` | Cross-reference secrets found in the topology |
| `archgraph` | Scale topology to the full project |
