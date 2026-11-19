# Module Reference

The 29 zero-configuration tool modules, the feature-gated `cost` module, and the optional `recommender_export` module are listed below. Each page follows the same structure: Overview, Required APIs, Required IAM, Tools, examples, and related modules.

Each module maps to a `--modules` flag value you pass at startup. Omit `--modules` to include every default module whose runtime prerequisites are configured. The `cost` module still requires `COST_REASONING_ENABLED=true` and a detailed billing export. Recommendation export requires `RECOMMENDER_BQ_EXPORT_ENABLED=true`; when an explicit module list is used, it must also contain `recommender_export`.

---

## Inventory Safety

List operations are bounded before their results are assembled in memory. APIs with caller pagination return `next_page_token` and `truncated`; the BigQuery adapter uses opaque pagination and returns per-item metadata errors without discarding successful rows, while its MCP resources request a bounded 1,000-item snapshot. General unpaged inventory endpoints stop at 1,000 returned items and expose `truncated` where applicable. Filtered Cloud Run/Functions inventories count accepted results separately from a 10,000-item raw scan cap, so excluded Gen 2 Functions do not consume the Cloud Run result budget and vice versa. The higher-cost Aura project summary uses a 100-resource cap. All-region Scheduler, Eventarc, Tasks, and Workflows discovery divides the same 1,000-item budget across discovered regions and reports per-region truncation as a coverage error. Kubernetes Service, Ingress/HTTPRoute, and NetworkPolicy listings follow continuation tokens and expose truncation. MCP tool and resource payloads also fail closed above 4 MiB. Narrow large inventories by region, namespace, kind, filter, or a service-specific page token rather than treating a truncated response as complete.

---

## Compute

| Module flag | Page | Tools | Mutation? |
|------------|------|-------|-----------|
| `gke` | [[GKE]] | `list_clusters`, `get_cluster_details`, `get_cluster_bottlenecks`, `scale_deployment` | yes — node pool resize (`MUTATIONS_ENABLED=true` only) |
| `gke_workloads` | [[GKE Workloads]] | `list_workloads`, `get_workload_details`, `list_services`, `list_ingresses`, `list_network_policies` | no |
| `gke_mesh` | [[GKE Mesh]] | `get_mesh_topology` | no |
| `cloudrun` | [[Cloud Run]] | `list_services`, `get_service_details`, `update_traffic`, `list_jobs`, `get_job_details`, `list_job_executions` | yes — traffic split (`MUTATIONS_ENABLED=true` only) |
| `functions` | [[Cloud Functions]] | `list`, `get_details` | no |

## Messaging & Events

| Module flag | Page | Tools | Mutation? |
|------------|------|-------|-----------|
| `pubsub` | [[Pub/Sub|Pub-Sub]] | `list_topics`, `inspect_topic_health`, `list_subscriptions` | no |
| `eventarc` | [[Eventarc]] | `list_triggers`, `get_trigger` | no |
| `scheduler` | [[Cloud Scheduler]] | `list_jobs` | no |
| `workflows` | [[Cloud Workflows]] | `list`, `list_executions` | no |
| `tasks` | [[Cloud Tasks]] | `list_queues` | no |

## Observability

| Module flag | Page | Tools | Mutation? |
|------------|------|-------|-----------|
| `logging` | [[Cloud Logging]] | `query_recent` | no |
| `monitoring` | [[Cloud Monitoring and Trace]] | `get_metrics`, `list_metric_descriptors`, `list_trace_services`, `list_alert_policies`, `list_uptime_checks`, `list_slos`, `list_dashboards`, `list_trace_dependency_edges` | no |
| `coverage` | [[Observability Coverage]] | `observability_coverage` | no |
| `incident` | [[Incident Diagnosis]] | `incident_diagnose` | no |

## Networking

| Module flag | Page | Tools | Mutation? |
|------------|------|-------|-----------|
| `networking` | [[Networking]] | `list_loadbalancers`, `list_url_maps`, `list_negs`, `list_api_gateways`, `list_vpc_networks`, `list_vpc_subnets`, `list_psc_endpoints` | no |
| `vpcaccess` | [[Serverless VPC Access]] | `list_connectors` | no |

## Data

| Module flag | Page | Tools | Mutation? |
|------------|------|-------|-----------|
| `cloudsql` | [[Cloud SQL]] | `list_instances` | no |
| `datastores` | [[Data Stores]] | `list_spanner_instances`, `list_alloydb_clusters`, `list_firestore_databases`, `list_memorystore_instances` | no |
| `storage` | [[Cloud Storage]] | `list_buckets`, `get_bucket_metadata`, `list_bucket_objects` | no |
| `secretmanager` | [[Secret Manager]] | `list` (metadata only — values never read) | no |

## IAM & Security

| Module flag | Page | Tools | Mutation? |
|------------|------|-------|-----------|
| `iam` | [[IAM]] | `test_permissions`, `get_resource_bindings`, `list_service_accounts` | no |
| `security` | [[Project Security Posture\|Security-Posture]] | `project_security_audit` — hierarchy, effective firewall, GKE exposure, KSA/GSA mappings, score | no |
| `tagging` | [[Resource Tagging]] | `list_resources` | no |

## Architecture & Intelligence

| Module flag | Page | Tools | Mutation? |
|------------|------|-------|-----------|
| `topology` | [[Service Topology]] | `get_service_topology` | no |
| `serverlessgraph` | [[Serverless Graph]] | `export_serverless_graph` | no |
| `archgraph` | [[Architecture Graph]] / [[Automatic Architecture Diagrams\|Automatic-Architecture-Diagrams]] | `export_architecture_graph`, `generate_architecture_diagram` | no |
| `drift` | [[Drift Detection\|Drift-Detection]] | `compare_environments` | no |
| `aura` | [[Aura Score]] | `get_aura_score`, `project_aura_summary`, `gke_get_aura_score`, `gcs_get_aura_score` | no |
| `supplychain` | [[Supply Chain]] | `list_artifact_registry_repos`, `list_artifact_registry_images`, `list_cloud_build_triggers`, `list_service_directory` | no |

## FinOps

| Module flag | Page | Tools | Mutation? |
|------------|------|-------|-----------|
| `cost` | [[Cost Reasoning]] | `cost_explain` | no — opt-in, chargeable BigQuery reads |
| `recommender_export` | [[Recommender BigQuery Export|Recommender-BigQuery-Export]] | `export_recommendations_to_bq` | yes — opt-in BigQuery writes, run only after user approval |

---

## Common Parameters

Every tool follows the same parameter conventions, so a prompt that works for one tool works for the next:

| Convention | Rule |
|---|---|
| Project | `project_id` selects the project: a configured environment alias (case-insensitive) or a configured project ID. Omit it to use the default environment. `gcp_get_service_topology` also accepts the older name `project` (deprecated). |
| Durations | The unit is part of the name. `lookback_minutes` is used for windows up to a day (logs, metrics, GKE health, incidents); `lookback_hours` for longer evidence windows (traces, architecture graph, mesh). `alignment_period_seconds` and `baseline_minutes` follow the same rule. Each tool's page lists its range and default. |
| Explicit intervals | Where a tool accepts `start_time` / `end_time`, both are RFC3339 and must be passed together; they override the lookback. |

## Using `--modules` to Limit Scope

```bash
# Only GKE and monitoring
GCP_PROJECT_ID=my-project ./aura-tracker-gcp --modules gke,monitoring

# Serverless stack only
GCP_PROJECT_ID=my-project ./aura-tracker-gcp --modules cloudrun,functions,pubsub,eventarc,scheduler,workflows,tasks

# Compare two configured environments
./aura-tracker-gcp --modules drift

# Cost reasoning only (also requires billing-export environment configuration)
GCP_PROJECT_ID=my-project COST_REASONING_ENABLED=true BILLING_EXPORT_DATASET=cloud_billing \
  ./aura-tracker-gcp --modules cost

# Recommendation export only (BigQuery dataset must already exist)
GCP_PROJECT_ID=my-project RECOMMENDER_BQ_EXPORT_ENABLED=true \
  RECOMMENDER_BQ_EXPORT_DATASET=operations \
  ./aura-tracker-gcp --modules recommender_export

# No tools at all (the context-resource catalog remains available)
GCP_PROJECT_ID=my-project ./aura-tracker-gcp --modules none
```

The resource catalog contains four static resources per configured environment plus six URI templates. Excluded modules do not initialize their GCP SDK clients at startup, reducing memory, startup time, and the set of API clients that can make requests. Module selection does not narrow Aura's ADC OAuth scope; IAM roles remain the access boundary. Built-in prompts are dependency-gated instead of advertising workflows whose required tools are absent.
