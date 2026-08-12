# Module: Eventarc

**Module flag:** `eventarc`
**Enabled by default:** yes

---

## Overview

The Eventarc module lists and inspects Eventarc triggers. Use it to audit event routing, destination services, Pub/Sub transport topics, service accounts, and event filter configurations.

---

## Enable This Module

```bash
GCP_PROJECT_ID=my-project ./aura-tracker-gcp --modules eventarc
```

---

## Required GCP APIs

```bash
gcloud services enable eventarc.googleapis.com
```

---

## Required IAM Permissions

| Role | Tools that need it |
|------|--------------------|
| `roles/eventarc.viewer` | All tools |

---

## Tools

### `gcp_eventarc_list_triggers`

Lists a bounded Eventarc trigger inventory in the project.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `region` | no | Region; `-` or omit for all regions |

**Returns:** Trigger name, region, destination kind/URN, Pub/Sub transport topic, service account, filters, labels, last-modified time, per-region errors, and `truncated`. All-region collection shares a 1,000-item budget across discovered regions.

---

### `gcp_eventarc_get_trigger`

Gets full configuration for a single Eventarc trigger including all event filters.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `location` | yes | Region |
| `trigger_name` | yes | Trigger name |

**Returns:** All event filters (attribute/operator/value), channel, transport config, destination, service account, creation time, labels.

---

## Prompt Examples

**Inventory**
> "List all Eventarc triggers in project my-project and their destination services."

**Audit by destination**
> "Which Eventarc triggers route events to Cloud Run services in project my-project?"

**Event filter audit**
> "Show me all Eventarc triggers that fire on `google.cloud.storage.object.v1.finalized` events."

**Orphan detection**
> "Are there any Eventarc triggers whose destination Cloud Run service no longer exists in project my-project?"

---

## Related Modules

| Module flag | Why you'd combine it |
|---|---|
| `pubsub` | Inspect the Pub/Sub transport topics used by triggers |
| `cloudrun` | Inspect the destination Cloud Run services |
| `functions` | Inspect the destination Cloud Functions |
| `serverlessgraph` | Map triggers in the full event-driven graph |
