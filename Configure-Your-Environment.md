# Configure Your Environment

> **First time here?** See [[Getting Started|Getting-Started]] for installation, auth, and common `--modules` combinations. This page is the complete reference for all environment variables and advanced configuration.

---

## Environment Variables

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `GCP_PROJECT_ID` | conditional | — | Legacy single-project configuration. Omit when using YAML `environments` or `GCP_ENVIRONMENTS_JSON`. |
| `GCP_ENVIRONMENTS_JSON` | no | — | JSON array of `{project_id, alias, default}` entries for container and Cloud Run deployments. Cannot be combined with legacy project settings. |
| `GOOGLE_APPLICATION_CREDENTIALS` | no | ADC | Path to service account key JSON file |
| `ANONYMIZE_ENABLED` | no | `false` | Set `true` to enable PII scrubbing on all tool outputs |
| `ANONYMIZE_CONFIG_PATH` | no | — | Path to YAML anonymization config file |
| `ANONYMIZE_PROJECT_ID` | no | `false` | Mask an unaliased project as `[GCP_PROJECT_ID]`. Projects with aliases are always returned by alias. |
| `RECOMMENDER_ENABLED` | no | `true` | Cloud Recommender efficiency signals; this Aura runtime default does not enable the Google API or grant IAM access in configured projects |
| `MUTATIONS_ENABLED` | no | `false` | Register the tools that change GCP resources (GKE node-pool scaling, Cloud Run traffic updates, and the export below). Off means a read-only server. YAML: `mutations_enabled: true` |
| `RECOMMENDER_BQ_EXPORT_ENABLED` | no | `false` | Register the optional `gcp_export_recommendations_to_bq` mutation tool; also needs `MUTATIONS_ENABLED=true` |
| `RECOMMENDER_BQ_EXPORT_DATASET` | no | — | Default destination dataset for recommendation exports; overrides `recommender_export.dataset` in YAML |
| `COST_REASONING_ENABLED` | no | `false` | Register the read-only `gcp_cost_explain` tool; requires a detailed billing export |
| `COST_REASONING_SOURCES_JSON` | no | — | Strict JSON array mapping environment aliases/project IDs to billing sources; mutually exclusive with YAML `sources` and legacy source settings |
| `COST_QUERY_PROJECT_ID` | no | default environment | Legacy shared-source setting: project that owns BigQuery cost-analysis jobs |
| `BILLING_EXPORT_PROJECT_ID` | no | query project | Legacy shared-source setting: project containing the detailed billing export |
| `BILLING_EXPORT_DATASET` | legacy cost only | — | Legacy shared-source dataset containing `gcp_billing_export_resource_v1_*` |
| `BILLING_EXPORT_TABLE` | no | auto-discovered | Legacy shared-source exact detailed export table |
| `COST_REASONING_TIMEZONE` | no | `UTC` | IANA timezone for complete calendar-day comparison windows |
| `COST_REASONING_HISTORY_DAYS` | no | `90` | Export history used for trends and first-seen classification, 14–366 days |
| `COST_QUERY_MAX_BYTES` | no | `5368709120` | Positive maximum bytes billed per cost-analysis statement (5 GiB default) |
| `SAFETY_ENABLED` | no | `true` | Set `false` to run enabled mutations without the user's approval, for local stdio development only. The server rejects this setting with SSE. |
| `MCP_TRANSPORT` | no | `stdio` | `stdio` or `sse`; any other value stops startup |
| `PORT` | no | `8080` | SSE port, from 1 to 65535 (Cloud Run sets this automatically) |
| `MCP_BASE_URL` | SSE | local loopback URL | Absolute public SSE URL, optionally including a route prefix such as `https://host.example/mcp`. Non-loopback URLs must use HTTPS. |
| `MCP_AUTH_MODE` | no | `required` | SSE caller authentication: `required`, or `disabled` for loopback-only development |
| `MCP_AUTH_AUDIENCE` | no | normalized `MCP_BASE_URL` | Expected Google ID-token audience |
| `MCP_AUTH_ALLOWED_EMAILS` | no | — | Optional comma-separated allowlist. When set, the token must contain a verified email in this list. |
| `TRACE_BACKEND` | no | `trace` | `trace` uses Cloud Trace v1 API; `monitoring` uses a Monitoring metric proxy |
| `GRAPH_TIMEOUT_SECONDS` | no | `120` | Outer timeout for graph discovery, from 1 to 3600 seconds |
| `GRAPHVIZ_DOT_PATH` | no | auto-discovered | Path to Graphviz `dot` for SVG diagrams; the repository `Dockerfile` installs it at `/usr/bin/dot`. Mermaid and DOT source need no executable |

> **Recommender setup is per project.** `RECOMMENDER_ENABLED` defaults to `true` inside Aura, but Aura cannot enable Google Cloud services or grant itself IAM access. Enable `recommender.googleapis.com` and grant the Aura runtime identity `roles/recommender.viewer` in every configured environment project. For example:
>
> ```bash
> gcloud services enable recommender.googleapis.com --project=your-dev-project-id
> gcloud services enable recommender.googleapis.com --project=your-preprod-project-id
> ```
>
> An alias such as `dev` or `preprod` is only an Aura selector; use the real project ID with `gcloud`.

---

## Environments, Aliases, and Defaults

Configure multiple GCP projects as environments in `~/.aura-tracker.yaml`:

```yaml
environments:
  - project_id: my-company-123
    alias: dev
    default: true
  - project_id: my-company-345
    alias: prod
```

Selection rules:

- With multiple projects, every project requires an alias and exactly one entry must have `default: true`.
- A single project is automatically the default; its alias is optional.
- Aliases are matched case-insensitively, so `prod`, `PROD`, and `PrOd` are equivalent.
- A configured project ID is also accepted as input. For example, both “check logs on prod” and “check logs on my-company-345” select the same project.
- When no environment is named, tools and built-in prompts use the default.
- An unknown alias or unconfigured project is rejected before making a GCP call.

When an alias exists, the real project ID is internal-only. Tool results, errors, structured content, generated prompts, MCP resources and URIs, architecture diagrams, and server instructions return `dev` or `prod`, never the associated project ID. The original user message can still contain a project ID if the user typed it, but the server does not repeat it.

Two-environment drift comparisons require both selectors explicitly. They resolve independently, must identify different configured projects, and remain symmetric. Output uses the aliases directly—for example, `missing_in: dev` and `present_in: prod`. Omit `components` for a whole-environment comparison, or name one or more components to narrow it. See [[Drift Detection|Drift-Detection]].

For one unaliased project, the legacy forms remain valid and the project ID may be shown:

```yaml
project_id: my-gcp-project-id
```

Do not combine `environments` with YAML `project_id` or `GCP_PROJECT_ID`; ambiguous configuration stops startup with an error.

For containers, provide the same list as JSON:

```bash
GCP_ENVIRONMENTS_JSON='[{"project_id":"my-company-123","alias":"dev","default":true},{"project_id":"my-company-345","alias":"prod"}]' \
  ./aura-tracker-gcp
```

---

## CLI Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--modules <list>` | *(all)* | Comma-separated list of module names to enable. Use `none` for zero tools. |
| `--version` | — | Print version string and exit. |

---

## Selecting Modules

Omit `--modules` to start 29 immediately active tool modules plus the selectable `cost` module. The `cost` tool remains absent unless cost reasoning is configured, so the zero-configuration surface is 71 read-only tools; `MUTATIONS_ENABLED=true` adds the 2 change tools, configured cost reasoning adds one more read-only tool, and the separately opt-in `recommender_export` module can add one more when mutations are enabled. Pass a comma-separated list to restrict startup:

```bash
# All modules (default)
GCP_PROJECT_ID=my-project ./aura-tracker-gcp

# Serverless stack only
GCP_PROJECT_ID=my-project ./aura-tracker-gcp \
  --modules cloudrun,functions,pubsub,eventarc,scheduler,workflows,tasks

# GKE-focused
GCP_PROJECT_ID=my-project ./aura-tracker-gcp \
  --modules gke,gke_workloads,gke_mesh,monitoring,logging

# Intelligence features only
GCP_PROJECT_ID=my-project ./aura-tracker-gcp \
  --modules aura,topology,archgraph,coverage

# One-call production diagnosis
GCP_PROJECT_ID=my-project ./aura-tracker-gcp --modules incident

# One-call project security posture audit
GCP_PROJECT_ID=my-project ./aura-tracker-gcp --modules security

# Compare two configured environments
./aura-tracker-gcp --modules drift

# One-call historical cost explanation
GCP_PROJECT_ID=my-project COST_REASONING_ENABLED=true BILLING_EXPORT_DATASET=cloud_billing \
  ./aura-tracker-gcp --modules cost

# Opt-in recommendation export mutation
GCP_PROJECT_ID=my-project MUTATIONS_ENABLED=true RECOMMENDER_BQ_EXPORT_ENABLED=true RECOMMENDER_BQ_EXPORT_DATASET=operations \
  ./aura-tracker-gcp --modules recommender_export

# Zero tools (the context-resource catalog remains available)
GCP_PROJECT_ID=my-project ./aura-tracker-gcp --modules none
```

The resource catalog contains four static resources per configured environment plus six URI templates. Modules excluded at startup also skip their GCP SDK client initialization, reducing startup work, memory use, and the set of API clients that can make requests. Module selection does not narrow Aura's ADC OAuth scope; use least-privilege IAM roles to restrict access. Prompts are registered only when their required modules are present: `optimize-bigquery-costs` requires `monitoring`, `audit-security-posture` requires `security`, and `incident-response-helper` requires `incident`.

Full module list: [[Module Reference]]

## Admin Setup Variables

The following variables configure `scripts/setup-iam.sh`; they are not all server runtime settings. The script is idempotent and works for new or existing `aura-tracker-mcp` service accounts. `MODULES` accepts the same comma-separated names as `--modules`; its default `all` provisions the default server surface, while `none` provisions only the always-on resources.

| Variable | Default | Setup effect when `true` |
|---|---|---|
| `PROJECT_ID` | required | Project that owns the `aura-tracker-mcp` service account |
| `PROJECT_IDS` | `PROJECT_ID` | Comma-separated workload project IDs (not aliases). Every API and role is reconciled in each, for the one service account |
| `MODULES` | `all` | Select the tool-module APIs and read-only roles to reconcile; use `none` or a comma-separated module list |
| `MUTATION_ROLES` | `false` | Reconcile the opt-in mutation roles (`container.admin`, `run.admin`, and `compute.viewer` for the node-pool size preview). The server still stays read-only until it runs with `MUTATIONS_ENABLED=true` |
| `RECOMMENDER_ENABLED` | `false` in the setup script | Enable `recommender.googleapis.com` and reconcile `roles/recommender.viewer` |
| `SECURITY_AUDIT_ENABLED` | `false` | Enable the project-audit APIs and reconcile the read-only security collector roles |
| `SECURITY_AUDIT_FLEET_PROJECT_ID` | `PROJECT_ID` | Fleet host project receiving GKE Hub Viewer and Connect Gateway Reader |
| `SECURITY_AUDIT_ORGANIZATION_ID` | empty | When set with security audit enabled, reconcile read-only hierarchy IAM and deny-policy roles on this organization |
| `SERVICE_HEALTH_ENABLED` | `false` | Enable `servicehealth.googleapis.com` and reconcile `roles/servicehealth.viewer` |
| `COST_REASONING_ENABLED` | `false` | Enable BigQuery/Cloud Asset APIs and reconcile cross-project cost-analysis roles |
| `COST_SOURCES` | empty | Several billing exports: comma-separated `QUERY_PROJECT:EXPORT_PROJECT:DATASET` entries (`EXPORT_PROJECT` may be empty to reuse the query project). Replaces `COST_QUERY_PROJECT_ID` / `BILLING_EXPORT_*` and requires `COST_REASONING_ENABLED=true` |
| `BILLING_DATASET_ACCESS` | `dataset` | `dataset` grants BigQuery Data Viewer only on each billing-export dataset (via a `GRANT ... ON SCHEMA` statement); `project` grants it on the whole export project |
| `LOCAL_IMPERSONATION_PRINCIPAL` | empty | Enable the IAM Service Account Credentials API and grant this `user:`, `group:`, or `serviceAccount:` principal Token Creator on the Aura Tracker service account for keyless local ADC |

The setup script always includes the APIs and roles used by the four static resource types, including `roles/storage.bucketViewer` for bucket enumeration and `roles/storage.objectViewer` for object listing. It enables `iamcredentials.googleapis.com`; Token Creator is granted only when `LOCAL_IMPERSONATION_PRINCIPAL` is provided. When it enables cost reasoning, also provide `BILLING_EXPORT_DATASET` (optionally with `COST_QUERY_PROJECT_ID` and `BILLING_EXPORT_PROJECT_ID`, which defaults to the query project) or list every export in `COST_SOURCES`. The administrator running the script needs permission to change the export datasets' access (for example BigQuery Data Owner on them). These switches are additive. A false or omitted value does not disable an API or revoke an existing role. Note that `RECOMMENDER_ENABLED` also controls the server at runtime, where its default is `true`; use `RECOMMENDER_ENABLED=false` on the server process to disable Recommender calls.

For multiple environments, run the script once with every workload project in `PROJECT_IDS`. Aura uses one identity for all environments, so `PROJECT_ID` names the project that owns that service account and `PROJECT_IDS` lists the real project IDs behind your aliases (aliases are server-side selectors, not IAM targets):

```bash
PROJECT_ID=aura-admin PROJECT_IDS=my-company-dev,my-company-prod bash scripts/setup-iam.sh

# with one billing export per region
PROJECT_ID=aura-admin PROJECT_IDS=my-company-dev,my-company-prod \
  COST_REASONING_ENABLED=true \
  COST_SOURCES=finops-eu::billing_eu,finops-us:billing-us-exports:billing_us \
  bash scripts/setup-iam.sh
```

Each cost source gets BigQuery Job User in its query project and BigQuery Data Viewer on its export dataset. Map the same sources to environments in `cost_reasoning.sources` in the user config file.

## User Config File

Environment selection, cost reasoning, and time-bounded security accepted risks can be configured in `~/.aura-tracker.yaml`:

```yaml
environments:
  - project_id: workload-dev-project
    alias: dev
    default: true
  - project_id: workload-prod-project
    alias: prod

cost_reasoning:
  enabled: true
  timezone: UTC
  history_days: 90
  max_bytes_billed: 5368709120
  sources:
    - environments: [dev]
      query_project_id: finops-dev-project
      export_project_id: billing-dev-project
      dataset: cloud_billing
      table: ""
    - environments: [prod]
      query_project_id: finops-prod-project
      export_project_id: billing-prod-project
      dataset: cloud_billing
      table: gcp_billing_export_resource_v1_ABCDEF_123456

recommender_export:
  enabled: false
  dataset: operations

security_audit:
  kubernetes_access: auto
  fleet_project_id: platform-fleet
  cluster_concurrency: 4
  per_cluster_timeout_seconds: 20
  max_resources_per_kind: 2000
  suppressions:
    - rule_id: PUB-001
      resource: "//run.googleapis.com/projects/workload-prod-project/locations/*/services/public-api"
      reason: "Approved public API behind the external application load balancer"
      owner: "platform-security@example.com"
      expires_at: "2026-12-01T00:00:00Z"
```

Security suppression resources support `*` and `?` wildcards. `rule_id`, `resource`, `reason`, and `expires_at` are mandatory; invalid entries stop startup, and expired entries no longer affect the score. Matched findings remain listed under **Suppressed accepted risks** for auditability.

`kubernetes_access: auto` first attempts the cluster endpoint and falls back to Connect Gateway. Use `direct` when every control plane is reachable, `connect_gateway` to prohibit direct access, or `disabled` to skip Kubernetes resources explicitly. Skipped or inaccessible clusters remain visible as incomplete coverage; they are never interpreted as clean.

Each cost source must name one or more configured aliases or project IDs. Every environment must be covered exactly once. A single central export can use one source with `environments: [dev, prod]`; the billing query still filters by the selected workload project.

Legacy scalar cost fields remain valid and define one shared source for every environment. YAML `sources`, `COST_REASONING_SOURCES_JSON`, and legacy source fields/environment variables are mutually exclusive. The global enabled, timezone, history, and byte-limit environment variables still override their YAML values. JSON configuration rejects unknown fields. See [[Cost Reasoning|Cost-Reasoning]] and [[Security Posture|Security-Posture]] for details.

The user config file is optional. A container or headless runtime without a discoverable/readable home directory starts from flags and environment variables instead of failing solely because `~/.aura-tracker.yaml` cannot be found. A malformed config file that can be read still stops startup.

---

## Enabling Authenticated SSE Mode

SSE mode exposes the server as an HTTP endpoint. Caller authentication is separate from the server's ADC credentials: ADC authorizes Aura Tracker to call GCP, while a Google ID token authorizes the MCP caller to call Aura Tracker.

```bash
MCP_TRANSPORT=sse \
MCP_BASE_URL=https://aura-tracker.my-org.com \
MCP_AUTH_MODE=required \
MCP_AUTH_AUDIENCE=https://aura-tracker.my-org.com \
MCP_AUTH_ALLOWED_EMAILS=operator@example.com \
PORT=8080 \
GCP_PROJECT_ID=my-project \
./aura-tracker-gcp
```

Clients must send a Google Accounts-issued ID token as `Authorization: Bearer <token>` on both SSE and message requests. Signature, canonical issuer, expiry, audience, and subject are validated. Query-string access tokens are not accepted. The audience defaults to the normalized `MCP_BASE_URL`; set `MCP_AUTH_AUDIENCE` when the identity provider issues tokens for a different explicit audience.

Each advertised session ID is cryptographically bound to the token's immutable issuer and subject plus its audience. A refreshed token for the same identity can continue the session even if its email changes; a different caller cannot post messages into it. The SSE stream and session table remain process-local.

For local development only, authentication can be disabled:

```bash
MCP_TRANSPORT=sse \
MCP_BASE_URL=http://localhost:8080 \
MCP_AUTH_MODE=disabled \
GCP_PROJECT_ID=my-project \
./aura-tracker-gcp
```

With authentication disabled, the server binds to `127.0.0.1` and rejects a non-loopback base URL. Public HTTP URLs, URLs containing credentials/query/fragment components, invalid ports, and `SAFETY_ENABLED=false` with SSE all fail startup.

### Deploy to Cloud Run

Cloud Run pulls images from Artifact Registry, so copy the official release image there first. The copy keeps the image's digest, signature and attestations valid. Use a fixed version, not `latest`:

```bash
# One-time: a Docker repository for Aura
gcloud artifacts repositories create aura --repository-format=docker --location=us-central1
gcloud auth configure-docker us-central1-docker.pkg.dev

# Copy the multi-arch release image (replace X.Y.Z with the release you deploy)
docker buildx imagetools create \
  --tag us-central1-docker.pkg.dev/MY_PROJECT/aura/aura-tracker-gcp:X.Y.Z \
  ghcr.io/asbrodova/aura-tracker-gcp:X.Y.Z

# Deploy (one instance; see "Run exactly one instance" below)
gcloud run deploy aura-tracker-gcp \
  --image us-central1-docker.pkg.dev/MY_PROJECT/aura/aura-tracker-gcp:X.Y.Z \
  --service-account aura-tracker-mcp@MY_PROJECT.iam.gserviceaccount.com \
  --set-env-vars GCP_PROJECT_ID=MY_PROJECT,MCP_TRANSPORT=sse,MCP_AUTH_MODE=required,MCP_AUTH_ALLOWED_EMAILS=operator@example.com \
  --max-instances=1 --session-affinity --timeout=3600 \
  --region us-central1

# The service URL exists only after the first deploy; point Aura at it.
URL="$(gcloud run services describe aura-tracker-gcp --region us-central1 --format 'value(status.url)')"
gcloud run services update aura-tracker-gcp --region us-central1 \
  --update-env-vars "MCP_BASE_URL=${URL},MCP_AUTH_AUDIENCE=${URL}"
```

For multiple environments, use a Cloud Run environment-variable file so commas inside the JSON value are not interpreted as `--set-env-vars` separators:

```yaml
# cloud-run-env.yaml
GCP_ENVIRONMENTS_JSON: '[{"project_id":"my-company-123","alias":"dev","default":true},{"project_id":"my-company-345","alias":"prod"}]'
MCP_TRANSPORT: sse
MCP_BASE_URL: https://aura-tracker.my-org.com
MCP_AUTH_MODE: required
MCP_AUTH_AUDIENCE: https://aura-tracker.my-org.com
MCP_AUTH_ALLOWED_EMAILS: operator@example.com
```

```bash
gcloud run deploy aura-tracker-gcp \
  --image us-central1-docker.pkg.dev/MY_PROJECT/aura/aura-tracker-gcp:X.Y.Z \
  --env-vars-file cloud-run-env.yaml \
  --max-instances=1 --session-affinity --timeout=3600 \
  --region us-central1
```

The repository also ships a declarative version of this service, [`deploy/cloud-run-sse.yaml.tmpl`](https://github.com/asbrodova/aura-tracker-gcp/blob/main/deploy/cloud-run-sse.yaml.tmpl), for `gcloud run services replace`.

In SSE mode, the MCP endpoint is `GET $MCP_BASE_URL/sse` and messages are sent to `POST $MCP_BASE_URL/message`. A path prefix in `MCP_BASE_URL` is preserved, so `https://host.example/mcp` mounts `/mcp/sse` and `/mcp/message`. Duplicate, dot, parent, escaped, backslash, query, fragment, and credential-bearing paths are rejected at startup.

To build the image from source instead, run `gcloud builds submit --tag us-central1-docker.pkg.dev/MY_PROJECT/aura/aura-tracker-gcp:local` in a clone of the repository.

### Run exactly one instance

An Aura SSE server is a single-instance service. These all live in the memory of the process that started the session:

| State | What breaks on a second instance |
|---|---|
| Live SSE stream | A message routed to another instance has no stream to answer on, so the client sees a dropped session |
| Approval plans (10-minute, single-use) | The user's approval reaches an instance that never made the preview; the change is refused and must be requested again |
| Rate limiter and Recommender quota gate | Each instance enforces its own budget, so the limits multiply |
| Architecture-graph and other caches | Results are recomputed and can differ between instances |

Session-signing keys are generated per process as well, so sharing them would not help. The supported deployment is therefore one instance:

| Cloud Run setting | Why |
|---|---|
| `--max-instances=1` | Never scale out |
| `--session-affinity` | Route a client back to the same instance (best effort); this matters during a deploy, when the old and new revision briefly run side by side and sessions on the old one end |
| `--timeout=3600` | Let an SSE stream stay open for up to an hour (the default 5 minutes drops it); clients reconnect after that |
| `--min-instances=0` (default) or `1` | With `0`, an idle service scales to zero and sessions start fresh; `1` keeps it warm at the cost of an always-on instance |

One instance serves many users: each SSE session is a long-lived request, and the default concurrency of 80 sessions per instance is plenty for a team. On startup in SSE mode Aura logs this requirement, and on Cloud Run it logs it as a warning naming these flags. If you need more capacity or high availability, run separate Aura services (for example one per team) rather than several instances of one service.

Bearer-authenticated SSE is intended for non-browser or same-origin clients that can set `Authorization`; native cross-origin `EventSource` clients are not supported by the current CORS/auth boundary.

The HTTP server limits request bodies to 2 MiB and headers to 64 KiB, applies bounded read/idle timeouts, and drains active connections for up to 10 seconds on `SIGINT` or `SIGTERM`.

---

## Anonymization Engine

The anonymization engine scrubs PII and credentials from successful results, structured content, tool errors, resources, and prompts before they leave the MCP server. Scrubbing traverses result metadata, annotations, resource links and URIs, prompt descriptions, embedded text resources, structured values, and JSON object keys. Off by default.

Project aliases are a separate, always-on privacy boundary: whenever an environment has an alias, its configured project ID is replaced even when `ANONYMIZE_ENABLED=false`. Use `ANONYMIZE_PROJECT_ID=true` only when a single project has no alias and should still be hidden.

When multi-environment cost routing is active, configured BigQuery query and billing-export project IDs are also always replaced with `[COST_PROJECT_ID]` before MCP results or errors are returned. This protection does not depend on `ANONYMIZE_ENABLED`.

### Enable with defaults

```bash
ANONYMIZE_ENABLED=true GCP_PROJECT_ID=my-project ./aura-tracker-gcp
```

### Enable with a YAML config file

```yaml
# anonymize.yaml
enabled: true
mode: local          # local | dlp | both
audit_only: false    # true = show what would be masked, mask nothing

# Add custom regex patterns beyond the 5 built-in ones
patterns:
  - name: internal_project_id
    regex: 'proj-[a-z0-9]{8}'
  - name: internal_ticket
    regex: 'JIRA-[0-9]+'

# Keys whose values are never masked (e.g. "name", "region")
json_key_whitelist:
  - name
  - region
  - project_id
```

```bash
ANONYMIZE_ENABLED=true \
ANONYMIZE_CONFIG_PATH=/path/to/anonymize.yaml \
GCP_PROJECT_ID=my-project \
./aura-tracker-gcp
```

See [[Security and Safety|Security-and-Safety#PII-Scrubbing-Anonymization-Engine]] for built-in patterns and audit mode details.

DLP and structured-output failures are fail-closed: if enabled content cannot be inspected or safely re-serialized, the server returns an error instead of emitting the original value.

Opaque image, audio, and blob payloads are withheld while anonymization is enabled because a text scrubber cannot prove them safe. Unsupported or future MCP content variants also fail closed. If masking two JSON keys would collapse them into the same key, the response is rejected rather than silently losing data. Pre-dispatch protocol errors use generic non-reflective messages, so unknown caller-supplied tool, prompt, resource, or method identifiers are not echoed back.
