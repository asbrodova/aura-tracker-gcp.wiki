# Getting Started & Module Configuration

> [!TIP]
> Aura is **read-only by default**: it cannot change anything in your projects unless you start it with `MUTATIONS_ENABLED=true`, and then only with your approval. See [[Read-Only by Default|Read-Only-by-Default]].

## Prerequisites

- **Go 1.27.4+** — [install](https://go.dev/dl/) (only needed if installing via Go toolchain or building from source)
- **One or more GCP projects** with billing enabled
- **`gcloud` CLI** — [install](https://cloud.google.com/sdk/docs/install)
- **A compatible AI client** — Codex, Claude Desktop, Claude Code, Cowork, or another client that can start a local MCP stdio server

---

## Install

**Homebrew (macOS / Linux) — recommended**

```bash
brew install --cask asbrodova/tap/aura-tracker-gcp
```

> **macOS Gatekeeper:** On first run macOS may block the binary with a "cannot be opened" warning. Fix with either:
> - `xattr -d com.apple.quarantine "$(which aura-tracker-gcp)"` in your terminal, then restart your AI client.
> - **System Settings → Privacy & Security** → scroll down to `aura-tracker-gcp` → click **Allow Anyway**, then restart your AI client.

**Direct binary download (all platforms)**

Download the archive for your platform from the [latest release](https://github.com/asbrodova/aura-tracker-gcp/releases/latest):

```bash
# macOS Apple Silicon
curl -L https://github.com/asbrodova/aura-tracker-gcp/releases/latest/download/aura-tracker-gcp_darwin_arm64.tar.gz \
  | tar xz && sudo mv aura-tracker-gcp /usr/local/bin/

# macOS Intel
curl -L https://github.com/asbrodova/aura-tracker-gcp/releases/latest/download/aura-tracker-gcp_darwin_amd64.tar.gz \
  | tar xz && sudo mv aura-tracker-gcp /usr/local/bin/

# Linux amd64
curl -L https://github.com/asbrodova/aura-tracker-gcp/releases/latest/download/aura-tracker-gcp_linux_amd64.tar.gz \
  | tar xz && sudo mv aura-tracker-gcp /usr/local/bin/
```

**Go toolchain**

```bash
go install github.com/asbrodova/aura-tracker-gcp/cmd/aura-tracker-gcp@latest
```

**Official container image**

Every release publishes a multi-arch image (`linux/amd64`, `linux/arm64`) to GitHub Container Registry, tagged `X.Y.Z`, `X.Y` and `latest`:

```bash
docker run --rm -i \
  --user "$(id -u):$(id -g)" \
  -e GCP_PROJECT_ID=my-project \
  -v "$HOME/.config/gcloud/application_default_credentials.json:/creds.json:ro" \
  -e GOOGLE_APPLICATION_CREDENTIALS=/creds.json \
  ghcr.io/asbrodova/aura-tracker-gcp:latest
```

The image runs as a non-root user and includes Graphviz for SVG diagrams. Each release image is signed with cosign (keyless, from the release workflow), and has an SBOM and a build-provenance attestation. Pin a version or digest in production and verify it before use:

```bash
gh attestation verify oci://ghcr.io/asbrodova/aura-tracker-gcp:X.Y.Z --owner asbrodova

cosign verify ghcr.io/asbrodova/aura-tracker-gcp:X.Y.Z \
  --certificate-identity-regexp '^https://github.com/asbrodova/aura-tracker-gcp/\.github/workflows/release\.yaml@refs/tags/v' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

**Build the container yourself**

```bash
git clone https://github.com/asbrodova/aura-tracker-gcp.git
cd aura-tracker-gcp
docker build -t aura-tracker-gcp:local .
```

The repository `Dockerfile` compiles from source with a pinned Go builder and produces the same runtime image.

**Build from source**

```bash
git clone https://github.com/asbrodova/aura-tracker-gcp.git
cd aura-tracker-gcp
go build ./...
```

---

## Authenticate with GCP

The server uses [Application Default Credentials (ADC)](https://cloud.google.com/docs/authentication/application-default-credentials). The fastest option for local development:

```bash
gcloud auth application-default login
```

Homebrew and direct-binary users do not need the repository setup script for authentication. Aura uses the identity supplied by ADC and that identity needs access to every configured project.

The Recommender integration is switched on inside Aura by default, but the Google Cloud API and IAM role are project-level settings. Enable the API and grant the Aura runtime identity access in each project:

```bash
AURA_PRINCIPAL="user:you@example.com" # or serviceAccount:name@project.iam.gserviceaccount.com

for AURA_PROJECT in your-dev-project-id your-preprod-project-id; do
  gcloud services enable recommender.googleapis.com \
    --project="$AURA_PROJECT"

  gcloud projects add-iam-policy-binding "$AURA_PROJECT" \
    --member="$AURA_PRINCIPAL" \
    --role="roles/recommender.viewer" \
    --condition=None
done
```

`AURA_PROJECT` is the loop variable: on each pass it contains one real GCP project ID. Replace `AURA_PRINCIPAL` with the user or service account that runs Aura. Aliases such as `dev` and `preprod` are Aura selectors and cannot be passed to `gcloud`.

### Use a Service Account

Create a dedicated service account with least-privilege roles (see [[Security and Safety|Security-and-Safety#Least-Privilege-IAM-Guide]]):

The helper below is stored in the source repository. Clone the repository before running it, even if the executable itself was installed through Homebrew:

```bash
git clone https://github.com/asbrodova/aura-tracker-gcp.git
cd aura-tracker-gcp

# Idempotent setup: provision APIs/roles for the default server surface
PROJECT_ID=my-project bash scripts/setup-iam.sh

# Match a restricted runtime module selection
PROJECT_ID=my-project MODULES=cloudrun,monitoring bash scripts/setup-iam.sh

# Optional: authorize a developer for keyless local impersonated ADC
PROJECT_ID=my-project LOCAL_IMPERSONATION_PRINCIPAL=user:developer@example.com \
  bash scripts/setup-iam.sh

# Optional APIs and roles can be enabled now or on a later run
PROJECT_ID=my-project RECOMMENDER_ENABLED=true bash scripts/setup-iam.sh
PROJECT_ID=my-project SERVICE_HEALTH_ENABLED=true bash scripts/setup-iam.sh

# Complete project security collectors, including Connect Gateway fallback
PROJECT_ID=my-project SECURITY_AUDIT_ENABLED=true bash scripts/setup-iam.sh

# Optional: allow an organization admin to add read-only ancestor IAM/deny access
PROJECT_ID=my-project SECURITY_AUDIT_ENABLED=true \
  SECURITY_AUDIT_ORGANIZATION_ID=123456789 bash scripts/setup-iam.sh

# Then create local ADC without a service-account key file
gcloud auth application-default login \
  --impersonate-service-account=aura-tracker-mcp@my-project.iam.gserviceaccount.com
```

Run the setup script as a team admin. It preserves an existing `aura-tracker-mcp` account and reconciles the selected modules' APIs and read-only roles on every run. `MODULES` defaults to `all`, matching normal server startup; use `none` for resources only or the same comma-separated list passed to `--modules`. Always-on resource setup includes BigQuery metadata, Cloud Run snapshots, Storage Bucket Viewer plus Object Viewer, and the IAM capability resource. When `LOCAL_IMPERSONATION_PRINCIPAL` is set, the script grants `roles/iam.serviceAccountTokenCreator` to that user, group, or service account on the Aura Tracker service account only. `SECURITY_AUDIT_ENABLED=true` adds distinct fleet/organization setup; Kubernetes object inspection also requires the RBAC template documented in [[Security Posture|Security-Posture#Required-APIs-and-IAM]]. `RECOMMENDER_ENABLED=true` and `SERVICE_HEALTH_ENABLED=true` force their optional APIs into a restricted module setup; `MUTATION_ROLES=true` reconciles the opt-in mutation roles. Setup flags are additive: false or omitted flags do not disable APIs or revoke access.

For multiple environments, the same ADC identity must have the required roles in every configured workload project. Aliases such as `dev` and `prod` are runtime chat selectors, not identifiers accepted by `gcloud`. Multi-environment cost routing additionally requires BigQuery Job User in every unique query project and BigQuery Data Viewer on every mapped export dataset. Run the setup script once where the shared Aura service account lives, then apply its additional cross-project and dataset grants manually; the current script does not automate a multi-project grant list. See [[Cost Reasoning|Cost-Reasoning#Multiple-environments-and-billing-sources]].

---

## Connect an AI Client

First find the installed executable:

```bash
which aura-tracker-gcp
```

Use the exact absolute path returned by this command. On Apple Silicon Homebrew normally returns `/opt/homebrew/bin/aura-tracker-gcp`; Intel macOS commonly returns `/usr/local/bin/aura-tracker-gcp`.

### Codex

Add Aura with the CLI:

```bash
codex mcp add aura-tracker-gcp \
  --env GCP_PROJECT_ID=my-project-id \
  -- "$(which aura-tracker-gcp)"
```

Run `codex mcp list` to verify the server. Codex app, CLI, and IDE extension share MCP settings from `~/.codex/config.toml`; a trusted project can instead use `.codex/config.toml`. See the [official Codex MCP setup](https://developers.openai.com/codex/mcp).

### Claude Desktop

Add to `claude_desktop_config.json`:
- **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "aura-tracker-gcp": {
      "command": "/absolute/path/to/aura-tracker-gcp",
      "env": {
        "GCP_PROJECT_ID": "my-project-id"
      }
    }
  }
}
```

Use the **absolute path** to the binary — relative paths and `~` are not expanded. Restart Claude Desktop after saving.

### Configure Multiple Environments

For local use, put the environment list in `~/.aura-tracker.yaml`:

```yaml
environments:
  - project_id: my-company-123
    alias: dev
    default: true
  - project_id: my-company-345
    alias: prod
```

Alternatively, MCP hosts that configure only environment variables can pass JSON:

```json
{
  "mcpServers": {
    "aura-tracker-gcp": {
      "command": "/absolute/path/to/aura-tracker-gcp",
      "env": {
        "GCP_ENVIRONMENTS_JSON": "[{\"project_id\":\"my-company-123\",\"alias\":\"dev\",\"default\":true},{\"project_id\":\"my-company-345\",\"alias\":\"prod\"}]"
      }
    }
  }
}
```

Multiple projects require aliases and exactly one default. Do not also set `GCP_PROJECT_ID` or YAML `project_id`.

If their billing exports live in different datasets, add `cost_reasoning.sources` to the same YAML file. A prompt that omits an environment uses the default environment and its source; a prompt naming `prod` uses only the source mapped to `prod`. See [[Cost Reasoning|Cost-Reasoning#Multiple-environments-and-billing-sources]] for separate-export, shared-export, and container JSON examples.

---

## Your First Query

Once connected, try these in your AI client:

With aliases configured:

```
Show me recent ERROR logs on PROD.
```

```
List my GKE workloads on dev.
```

Aliases ignore case, and a configured project ID is also accepted as input. Responses for aliased environments contain only the alias. If you do not name an environment, the default is used.

With two or more environments configured, try a symmetric drift comparison:

```
Find drifts between dev and prod.
```

```
Compare only Cloud Run and GKE between dev and prod.
```

The response uses exact aliases—such as **Missing in dev** or **Missing in prod**—rather than calling either environment a baseline or target. See [[Drift Detection|Drift-Detection]].

With a legacy unaliased project:

```
List my Cloud Run services in project my-project
```

```
What is the Aura Score summary for project my-project?
```

```
Show me recent ERROR logs for project my-project
```

```
I need a project security audit. Show Critical, High, Medium, Low, the score, and any coverage gaps.
```

If you get a permissions error, verify your setup:

```
Test my IAM permissions for project my-project
```

This calls `gcp_iam_test_permissions` and returns a per-permission `allowed: true/false` breakdown. Compare against [[Security and Safety|Security-and-Safety#Least-Privilege-IAM-Guide]].

---

## Why Module Selection Matters

By default, the 29 zero-configuration modules register 71 read-only tool definitions, including project security audit and environment drift detection. `MUTATIONS_ENABLED=true` adds the 2 change tools (GKE node-pool scaling and Cloud Run traffic updates). Cost reasoning adds the 30th selectable module and one more read-only tool only when its detailed billing export is explicitly configured. The optional recommendation-export module, which writes to BigQuery, can add one more tool when mutations are enabled. Many AI clients include the available tool catalog or tool definitions in model context; a larger catalog can therefore affect token use and latency depending on the client and model.

**That has a real cost:**

- More tool schemas = more tokens consumed per prompt
- More tokens = slower first-token latency
- More tokens = higher cost per call on hosted models with per-token pricing

**The fix is the `--modules` flag.** Load only the tools relevant to what you're doing right now. For a Cloud Run debugging session you don't need GKE Mesh, Spanner, or Supply Chain schemas in every prompt.

When a module is excluded, the server also skips initializing that module's GCP SDK client, reducing startup work, memory use, and the set of GCP API clients that can make requests. Module selection does not narrow Aura's ADC OAuth scope; least privilege is enforced with IAM roles.

---

## Selecting Modules

Pass a comma-separated list to `--modules`:

```bash
# Only load Cloud Run and Pub/Sub tools
GCP_PROJECT_ID=my-project ./aura-tracker-gcp --modules cloudrun,pubsub

# Load all modules (default — good for exploration)
GCP_PROJECT_ID=my-project ./aura-tracker-gcp

# Zero tools — the context-resource catalog remains available
GCP_PROJECT_ID=my-project ./aura-tracker-gcp --modules none
```

The resource catalog contains four static resources per configured environment plus six URI templates. See [[MCP Resources Reference|MCP-Resources-Reference]].

Prompts follow their dependencies: the BigQuery optimization prompt is absent without `monitoring`, the security prompt is absent without `security`, and the incident prompt is absent without `incident`.

---

## Common Module Combinations

Pick the combination that matches your current task. These are starting points — mix and match as needed.

| Goal | `--modules` value |
|------|-------------------|
| **Serverless event-driven stack** | `cloudrun,functions,pubsub,eventarc,scheduler,workflows,tasks` |
| **GKE investigation** | `gke,gke_workloads,gke_mesh,monitoring,logging` |
| **Health & efficiency audit** | `aura,monitoring,cloudrun` |
| **Security posture & IAM review** | `security,iam,logging` |
| **Current efficiency optimization** | `aura,monitoring,cloudsql` |
| **Historical cost explanation** | `cost` (also set `COST_REASONING_ENABLED=true` and billing-export configuration) |
| **Recommendation snapshot to BigQuery** | `recommender_export` (also enable and configure the export) |
| **Architecture export** | `archgraph,serverlessgraph,topology` |
| **Data stores** | `cloudsql,datastores,storage` |
| **Observability gap analysis** | `coverage,monitoring,logging,cloudrun` |
| **Production incident diagnosis** | `incident` |
| **Environment drift detection** | `drift` |

**Tip:** for a focused debugging session, start narrow. It's easy to restart the server with additional modules if you need them.

---

## Connect to Other AI Clients

Aura uses MCP stdio transport by default: it reads JSON-RPC from stdin and writes to stdout. Any client that supports local MCP stdio servers can connect to it.

For HTTP/SSE mode, Google ID-token authentication is required by default and public base URLs must use HTTPS. See [[Configure Your Environment|Configure-Your-Environment#enabling-authenticated-sse-mode]].

---

## Next Steps

| Topic | Page |
|-------|------|
| All environment variables | [[Configure Your Environment\|Configure-Your-Environment]] |
| Safety defaults and mutation approval boundary | [[Safety & Cost Safeguards\|Safety-and-Cost-Safeguards]] |
| PII scrubbing setup | [[Security and Safety\|Security-and-Safety#PII-Scrubbing-Anonymization-Engine]] |
| All module names and what they expose | [[Module Reference\|Module-Reference]] |
| Aura Score explained | [[Aura Score\|Aura-Score]] |
| Built-in prompt workflows | [[Built-in Prompts and Workflows\|Built-in-Prompts-and-Workflows]] |
| Historical cost reasoning | [[Cost Reasoning\|Cost-Reasoning]] |
| Environment drift detection | [[Drift Detection\|Drift-Detection]] |
| Recommendation export | [[Recommender BigQuery Export\|Recommender-BigQuery-Export]] |
