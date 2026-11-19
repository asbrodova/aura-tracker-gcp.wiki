# Module: IAM

**Module flag:** `iam`
**Enabled by default:** yes

---

## Overview

The IAM module provides read-only access to IAM permissions, resource bindings, and service accounts. Use it to pre-flight permission checks before running other tools, audit role assignments, and inventory service accounts.

---

## Enable This Module

```bash
GCP_PROJECT_ID=my-project ./aura-tracker-gcp --modules iam
```

---

## Required GCP APIs

```bash
gcloud services enable iam.googleapis.com cloudresourcemanager.googleapis.com
```

---

## Required IAM Permissions

| Role | Tools that need it |
|------|--------------------|
| `roles/iam.securityReviewer` | All tools |

---

## Tools

### `gcp_iam_test_permissions`

Tests which IAM permissions the server's identity holds on the project. With an explicit `permissions` argument it tests exactly that bounded set. Without it, the tool tests the same set as the always-on `gcp://{project}/iam/my-permissions` resource: the permissions of the enabled modules plus the always-on resources, so disabled tools do not create misleading failures. Write permissions (`container.clusters.update`, `run.services.update`) are included only when the server runs with `MUTATIONS_ENABLED=true`. Requests are batched at 100 permissions per API call.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `permissions` | no | Unique list of up to 100 permissions. Omit to check every permission the enabled modules and MCP resources use. |

**Returns:** List of `{permission, allowed}` pairs. The `gcp://{project}/iam/my-permissions` resource returns the same default check split into `granted` and `denied`.

Cross-project cost reasoning also needs permissions on the query project and billing-export dataset. This workload-project preflight cannot prove those remote grants; verify them separately as described in [[Cost Reasoning|Cost-Reasoning#Required-APIs-and-IAM]].

**Use case:** Run this first when setting up the server to verify least-privilege role assignments.

---

### `gcp_iam_get_resource_bindings`

Gets IAM role→members bindings for a specific GCP resource.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Configured environment that must own the URN; default environment when omitted |
| `urn` | yes | Resource URN in the format `urn:gcp:{kind}:{region}:{project}:{resource-path}` |

**Supported `kind` values:**

| Kind | Resource |
|------|---------|
| `storage_bucket` | Cloud Storage bucket IAM policy |
| `project` | Project-level IAM policy |

**Returns:** List of `{role, members[], condition}` bindings. Project policies are read at policy version 3, so a conditional binding carries its `condition` (title and expression).

**Example URN:**
```
urn:gcp:storage_bucket:-:my-project:my-bucket
urn:gcp:project:-:my-project:my-project
```

The project embedded in the URN must match the selected configured environment. For bucket policies, Aura Tracker also verifies the bucket's owning project before returning bindings.

---

### `gcp_iam_list_service_accounts`

Lists service accounts in the project.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `page_size` | no | Maximum service accounts to return, 1–1,000 (default: 250) |
| `page_token` | no | Opaque `next_page_token` from a previous call |

**Returns:** Service account name, email, display name, description, disabled status, unique ID, `next_page_token`, and `truncated`.

---

## Prompt Examples

**Permission preflight**
> "Test my IAM permissions for project my-project and tell me which required permissions are missing."

**Bucket policy audit**
> "Show me the IAM bindings for Cloud Storage bucket `my-data-bucket` in project my-project."

**Service account inventory**
> "List all service accounts in project my-project. Which ones are disabled?"

**Overpermission audit**
> "Which service accounts in project my-project have the `roles/editor` or `roles/owner` role?"

**allUsers check**
> "Are any Cloud Storage buckets in project my-project accessible to `allUsers` or `allAuthenticatedUsers`?"

---

## Related Modules

| Module flag | Why you'd combine it |
|---|---|
| `cloudrun` | Audit `roles/run.invoker` bindings on Cloud Run services |
| `storage` | Combine bucket metadata with IAM binding audit |
| `gke_workloads` | Match workload service accounts to their IAM roles |
| `cost` | Preflight workload-project access used by cost enrichment |

## Security Posture Integration

The `security` module performs a broader IAM assessment than the three interactive IAM tools on this page. A project audit:

- walks the project parent chain and reads organization and folder allow policies;
- collects IAM v2 deny policies at every readable hierarchy scope;
- preserves binding conditions and distinguishes direct from inherited evidence;
- correlates public or privileged grants with Secret Manager, serverless endpoints, service accounts, and Kubernetes identities;
- checks direct KSA principals, namespace principal sets, and legacy KSA-to-GSA impersonation bindings.

Ancestor access is deliberately explicit. If an organization or folder policy cannot be read, the report records that exact scope as partial instead of treating the missing policy as safe. See [[Project Security Posture|Security-Posture#Required-APIs-and-IAM]].
