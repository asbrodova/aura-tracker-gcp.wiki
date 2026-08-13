# MCP Resources Reference

MCP Resources are **read-only data sources** that the LLM can access directly without a tool call. They are always available regardless of which `--modules` are enabled, as long as the required GCP APIs are accessible.

Unlike tools, resources are identified by URI rather than name. The LLM reads them as context when composing answers.

Resource content is fail-closed at 4 MiB after project-alias replacement and anonymization. Inventory-backed resources also inherit adapter-side item caps. If a resource is too large, use the equivalent paginated tool or narrow the request; the server returns an error instead of constructing an unbounded MCP response.

In the URI templates below, `{project}` is an environment selector, not necessarily a literal GCP project ID. It accepts a configured alias or project ID. For an aliased environment, resource listings, returned content, and generated URIs expose only the alias—for example, `gcp://dev/bigquery/datasets`. Use static resource URIs exactly as advertised by `resources/list`; aliases in chat and template resolution are case-insensitive. If a single project has no alias, its project ID remains visible.

---

## Static Resources

These URIs resolve to a bounded snapshot of the resource type.

### `gcp://{project}/bigquery/datasets`

All BigQuery datasets in the project.

**Returns:** Up to 1,000 dataset records with ID, location, description, default table expiration, labels, creation time, truncation state, and per-dataset metadata errors. If truncated, use the Google Cloud console/SDK for continuation; this static MCP resource has no continuation parameter.

**Required API:** `bigquery.googleapis.com`
**Required role:** `roles/bigquery.metadataViewer`

---

### `gcp://{project}/cloudrun/services`

Bounded Cloud Run service inventory across all regions.

**Returns:** Service name, region, URL, last-modified timestamp, labels, and truncation state.

**Required API:** `run.googleapis.com`
**Required role:** `roles/run.viewer`

---

### `gcp://{project}/storage/buckets`

All Cloud Storage buckets in the project.

**Returns:** Bucket name, location, storage class, creation time, labels.

**Required API:** `storage.googleapis.com`
**Required roles:** `roles/storage.bucketViewer` for bucket enumeration/metadata and `roles/storage.objectViewer` for object listings

---

### `gcp://{project}/iam/my-permissions`

The effective IAM permissions held by the server's identity (the service account or ADC principal).

**Returns:** Per-permission `allowed: true/false` for the active module set plus the four always-on resources. Disabled/absent optional modules do not inflate the claimed capability set.

**Required API:** `cloudresourcemanager.googleapis.com`
**Required role:** The caller needs no special role — this tests the caller's own permissions.

**Use case:** Read this resource first in any automated workflow to understand the audit scope before calling tools.

---

## Template Resources

These URIs are resolved at read time by substituting path segments.

### `gcp://{project}/bigquery/{dataset}/tables`

Up to 1,000 tables in a BigQuery dataset with row counts, sizes, schema summaries, truncation state, and per-table metadata errors. If truncated, use the Google Cloud console/SDK for continuation; this URI template has no continuation parameter.

**Required:** dataset ID in the path.

---

### `gcp://{project}/bigquery/{dataset}/{table}/schema`

Full field definitions for a BigQuery table, including nested fields.

**Required:** dataset ID and table ID in the path.

---

### `gcp://{project}/cloudrun/{region}/{service}`

A snapshot of a single Cloud Run service: URL, traffic splits, container image, CPU/memory limits.

**Required:** region and service name in the path.

---

### `gcp://{project}/cloudrun/{region}/{service}/revisions`

Recent immutable Cloud Run revision history with create/update times, readiness and conditions, runtime service account, safe configuration fingerprints, container image/resource metadata, current latest revision, and traffic allocation. Environment and secret values are never returned.

**Required:** region and service name in the path.

---

### `gcp://{project}/storage/{bucket}`

Metadata for a single Cloud Storage bucket: versioning, lifecycle rules, uniform access control, public access prevention, CORS, retention policy.

**Required:** bucket name in the path.

---

### `gcp://{project}/storage/{bucket}/objects`

A summary of objects in a Cloud Storage bucket (configuration summary, not a full object listing).

**Required:** bucket name in the path.

---

## Using Resources in Practice

Resources are most useful when the LLM needs persistent context across a multi-step workflow. For example, an operator can read `gcp://prod/iam/my-permissions` to diagnose the server identity's access in the `prod` environment. The `audit-security-posture` prompt instead calls `gcp_project_security_audit` directly so its findings and coverage are computed deterministically.

You can also explicitly direct the LLM to read a resource:

> "Read the BigQuery datasets resource for dev and tell me which datasets have no description."

> "Use the Cloud Run services resource for PROD to list all services that have more than one revision receiving traffic."
