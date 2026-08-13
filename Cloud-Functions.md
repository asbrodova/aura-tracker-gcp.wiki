# Module: Cloud Functions

**Module flag:** `functions`
**Enabled by default:** yes

---

## Overview

The Cloud Functions module lists and inspects both Gen 1 and Gen 2 Cloud Functions. Use it to audit function configuration, runtime versions, service accounts, VPC connectivity, and resource allocation.

---

## Enable This Module

```bash
GCP_PROJECT_ID=my-project ./aura-tracker-gcp --modules functions
```

---

## Required GCP APIs

```bash
gcloud services enable cloudfunctions.googleapis.com
```

---

## Required IAM Permissions

| Role | Tools that need it |
|------|--------------------|
| `roles/cloudfunctions.viewer` | All tools |

---

## Tools

### `gcp_functions_list`

Lists a bounded Cloud Functions inventory in the project.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `region` | no | Filter by region; `-` or omit for all regions |
| `generation` | no | `1`, `2`, or `both` (default: `both`) |

**Returns:** Function name, region, generation, runtime/state metadata available from the backing API, URL, labels, and `truncated`. Combined Gen 1/Gen 2 discovery returns up to 1,000 accepted functions. Gen 2 filtering has an independent 10,000-service raw scan cap, so ordinary Cloud Run services do not consume the function result budget.

---

### `gcp_functions_get_details`

Gets full configuration for a single Cloud Function.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `region` | yes | Region |
| `function_name` | yes | Function name |
| `generation` | no | `1` or `2`; omit to auto-detect |

**Returns:** Entry point, runtime, memory (MB), CPU, timeout, min/max instances, service account, VPC connector, ingress settings, environment variable names, trigger details, build config.

Auto-detection falls back from Gen 2 to Gen 1 only after a typed Gen 2 `NotFound`. Permission, deadline, unavailable, quota, or client-initialization errors are returned directly instead of being masked by a Gen 1 attempt.

---

## Prompt Examples

**Inventory**
> "List all Cloud Functions in project my-project and group them by generation (Gen 1 vs Gen 2)."

**Runtime audit**
> "Which Cloud Functions are still using deprecated runtimes like `nodejs10` or `python37`?"

**Security audit**
> "Which Cloud Functions have their ingress set to `ALLOW_ALL` (publicly accessible)?"

**Resource check**
> "Which Cloud Functions in project my-project are using more than 1 GB of memory?"

---

## Related Modules

| Module flag | Why you'd combine it |
|---|---|
| `eventarc` | See which Eventarc triggers invoke these functions |
| `pubsub` | Find the Pub/Sub topics that trigger these functions |
| `serverlessgraph` | Map functions in the full event-driven service graph |
| `iam` | Audit service account permissions for function identities |
| `security` | Correlate HTTP ingress, transport security, public IAM, and runtime identity risk |
