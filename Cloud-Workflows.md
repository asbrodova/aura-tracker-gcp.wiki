# Module: Cloud Workflows

**Module flag:** `workflows`
**Enabled by default:** yes

---

## Overview

The Cloud Workflows module lists workflows and their execution history. Use it to audit workflow definitions, track execution outcomes, and identify long-running or failed executions.

---

## Enable This Module

```bash
GCP_PROJECT_ID=my-project ./aura-tracker-gcp --modules workflows
```

---

## Required GCP APIs

```bash
gcloud services enable workflows.googleapis.com
```

---

## Required IAM Permissions

| Role | Tools that need it |
|------|--------------------|
| `roles/workflows.viewer` | All tools |

---

## Tools

### `gcp_workflows_list`

Lists Cloud Workflows in the project.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `region` | no | Region; `-` or omit for all regions |

**Returns:** Workflow name, region, state, revision ID, description, last-modified time, labels, service account, call-log and execution-history levels, KMS key name, environment variable names (never values), `source_sha256` when the list includes the definition (never the source itself), per-region errors, and `truncated`. All-region collection shares a 1,000-item budget across discovered regions.

---

### `gcp_workflows_list_executions`

Lists recent executions of a workflow.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `region` | yes | Region |
| `workflow_name` | yes | Workflow name |
| `limit` | no | Max executions to return (default: 20) |

**Returns:** Execution ID, state (`SUCCEEDED` / `FAILED` / `CANCELLED` / `ACTIVE`), start time, end time, duration, error message (for failed executions).

---

## Prompt Examples

**Inventory**
> "List all Cloud Workflows in project my-project."

**Failure audit**
> "Show me the last 20 executions of the `data-pipeline` workflow in `us-central1` — how many failed?"

**Long-running detection**
> "Which workflow executions in project my-project have been running for more than 10 minutes?"

---

## Related Modules

| Module flag | Why you'd combine it |
|---|---|
| `scheduler` | Find Scheduler jobs that trigger these workflows |
| `eventarc` | Find Eventarc triggers that invoke these workflows |
| `pubsub` | Find Pub/Sub topics used within workflows |
| `logging` | Fetch execution logs for failed workflow steps |
