# Module: Secret Manager

**Module flag:** `secretmanager`
**Enabled by default:** yes

---

## Overview

The Secret Manager module lists secret metadata — names, labels, create times, and replication policies. **Secret values are never read.** This is by design: the tool provides inventory and audit capability without any risk of credential exposure.

---

## Enable This Module

```bash
GCP_PROJECT_ID=my-project ./aura-tracker-gcp --modules secretmanager
```

---

## Required GCP APIs

```bash
gcloud services enable secretmanager.googleapis.com
```

---

## Required IAM Permissions

| Role | Tools that need it |
|------|--------------------|
| `roles/secretmanager.viewer` | All tools |

> `roles/secretmanager.viewer` grants access to list secrets and view metadata only. It does not grant access to secret values (`secretmanager.versions.access` is a separate permission never used by this module).

---

## Tools

### `gcp_secretmanager_list`

Lists bounded secret metadata in the project.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `filter` | no | [Secret Manager filter expression](https://cloud.google.com/secret-manager/docs/filtering) |
| `include_references` | no | Scan Cloud Run specifications for secret references (default: `false`) |

**Returns:** Secret name, create time, labels, replication type, Cloud Run references when requested, `truncated`, and `references_truncated`. Secret collection and optional reference scanning each stop at 1,000 upstream items; `references_truncated` explicitly identifies an incomplete best-effort reference scan. Secret payloads are never requested.

---

## Prompt Examples

**Inventory**
> "List all secrets in project my-project."

**Rotation audit**
> "Which secrets in project my-project do not have automatic rotation configured?"

**Label audit**
> "Which secrets in project my-project are missing the `owner` or `service` label?"

**Usage audit (combined with topology)**
> "Cross-reference the secrets in project my-project with the Cloud Run services that reference them via environment variables."

---

## Related Modules

| Module flag | Why you'd combine it |
|---|---|
| `topology` | `gcp_get_service_topology` discovers which Cloud Run services reference each secret |
| `iam` | Audit which service accounts have `secretmanager.versions.access` on sensitive secrets |
| `cloudrun` | Find Cloud Run services that mount secrets as volumes or env vars |
| `security` | Check public/inherited access, enabled versions, overdue rotation, and referenced secrets without schedules |
