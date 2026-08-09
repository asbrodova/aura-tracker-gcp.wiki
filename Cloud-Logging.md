# Module: Cloud Logging

**Module flag:** `logging`
**Enabled by default:** yes

---

## Overview

The Cloud Logging module fetches recent log entries filtered by severity and resource type. Use it for rapid incident triage, error pattern identification, and audit log review.

---

## Enable This Module

```bash
GCP_PROJECT_ID=my-project ./aura-tracker-gcp --modules logging
```

---

## Required GCP APIs

```bash
gcloud services enable logging.googleapis.com
```

---

## Required IAM Permissions

| Role | Tools that need it |
|------|--------------------|
| `roles/logging.viewer` | All tools |

---

## Tools

### `gcp_logging_query_recent`

Fetches recent Cloud Logging entries using a filter expression.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `filter` | no | Native Cloud Logging filter; the server always appends the bounded time window |
| `resource_type` | no | Structured monitored-resource selector, e.g. `cloud_run_revision` |
| `resource_name` | no | Convenience name for known resource types; maps to `service_name` for Cloud Run and `cluster_name` for GKE |
| `resource_labels` | no | Exact resource-label map, e.g. `service_name` and `location` |
| `min_severity` | no | Minimum severity; defaults to `WARNING` for structured queries |
| `lookback_minutes` | no | Lookback window in minutes (default: 60, maximum: 1440) |
| `max_entries` | no | Maximum entries (default: 50, maximum: 500) |

**Returns:** Timestamp, severity, bounded payload text, payload type, resource type and labels, entry labels, log name, insert ID, HTTP status and latency, trace/span IDs, the applied filter, and truncation state. Cloud Audit Log payloads also include a change category, method/resource/principal, status, changed field paths, and IAM binding deltas when present.

---

## Prompt Examples

**Error triage**
> "Show me the last 50 ERROR logs from Cloud Run services in project my-project over the past 2 hours."

**Service-specific logs**
> "Fetch recent ERROR and CRITICAL logs for the Cloud Run service `payments-api` in project my-project."

**Audit log review**
> "Show me recent `cloudaudit.googleapis.com/activity` logs for project my-project — any IAM policy changes?"

**Filter by trace**
> "Find all logs in project my-project associated with trace ID `abc123def456`."

---

## Related Modules

| Module flag | Why you'd combine it |
|---|---|
| `cloudrun` | Get service context alongside its logs |
| `monitoring` | Correlate log error spikes with metric anomalies |
| `aura` | Aura Score includes log-based error signals for GKE |
| `coverage` | Coverage analysis checks whether logging signals exist per node |
