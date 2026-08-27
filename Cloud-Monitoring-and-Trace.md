# Module: Cloud Monitoring & Trace

**Module flag:** `monitoring`
**Enabled by default:** yes

---

## Overview

The Cloud Monitoring & Trace module provides broad observability: time-series metrics, alert policies, uptime checks, SLOs, dashboards, and trace-based service dependency graphs.

---

## Enable This Module

```bash
GCP_PROJECT_ID=my-project ./aura-tracker-gcp --modules monitoring
```

---

## Required GCP APIs

```bash
gcloud services enable monitoring.googleapis.com cloudtrace.googleapis.com
```

---

## Required IAM Permissions

| Role | Tools that need it |
|------|--------------------|
| `roles/monitoring.viewer` | All monitoring tools |
| `roles/cloudtrace.user` | Trace tools |

---

## Tools

### `gcp_monitoring_get_metrics`

Fetches time-series metric data for a resource.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `metric_type` | yes | Full metric type, e.g. `run.googleapis.com/request_count` |
| `lookback_minutes` | no | Relative window from 1–1440 minutes (default: 60); ignored when a complete explicit interval is supplied |
| `start_time` | no | Explicit RFC3339 interval start; requires `end_time`; the interval cannot exceed 1,440 minutes |
| `end_time` | no | Explicit RFC3339 interval end; requires `start_time` and must be later |
| `alignment_period_seconds` | no | Aggregation bucket size from 10–86,400 seconds (default: 60) |
| `resource_labels` | no | Exact monitored-resource label map, at most 20 entries |
| `metric_labels` | no | Exact metric-label map, at most 20 entries, e.g. `response_code_class: 5xx` |
| `per_series_aligner` | no | Explicit aligner; default `ALIGN_NONE` preserves raw values |
| `cross_series_reducer` | no | Optional reducer; requires a non-`NONE` aligner |
| `group_by_fields` | no | Labels retained during reduction, at most 20 entries |
| `max_time_series` | no | Maximum labeled series returned, 1–1,000 (default: 100) |

**Returns:** Every labeled time series with resource/metric labels, type, unit, scalar points or distribution summaries, plus a backward-compatible `points` view of the first series.

---

### `gcp_monitoring_list_metric_descriptors`

Lists available metric descriptors, optionally filtered by prefix.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `filter` | no | Monitoring filter expression, for example `metric.type = starts_with("custom.")` |
| `page_size` | no | Maximum descriptors to return, 1–1,000 (default: 250) |
| `page_token` | no | Opaque `next_page_token` from a previous call |

**Returns:** Metric type, display name, description, kind (GAUGE/DELTA/CUMULATIVE), value type, unit, labels, `next_page_token`, and `truncated`.

---

### `gcp_trace_list_services`

Lists services that have sent traces to Cloud Trace.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `page_size` | no | Maximum trace records or time series to inspect, 1–1,000 (default: 250) |
| `page_token` | no | Opaque `next_page_token` from a previous call |

**Returns:** Service names with trace activity, selected `backend`, `next_page_token`, and `truncated`.

---

### `gcp_monitoring_list_alert_policies`

Lists Cloud Monitoring alert policies.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `filter` | no | Monitoring alert-policy filter expression, for example `enabled="true"` |
| `page_size` | no | Maximum policies to return, 1–1,000 (default: 250) |
| `page_token` | no | Opaque `next_page_token` from a previous call |

**Returns:** Policy name, display name, enabled/disabled, severity, condition names, `next_page_token`, and `truncated`.

---

### `gcp_monitoring_list_uptime_checks`

Lists uptime check configurations.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |

**Returns:** Check name, display name, monitored resource (URL or IP), check period, timeout, checker type (global/regional).

---

### `gcp_monitoring_list_slos`

Lists Service Level Objectives.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `service_name` | no | Filter by Monitoring service-name suffix |

**Returns:** SLO name, display name, goal (0–1), calendar period, SLI type (request-based or windows-based).

---

### `gcp_monitoring_list_dashboards`

Lists Cloud Monitoring dashboards.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |

**Returns:** Dashboard name, display name, etag, create time.

---

### `gcp_trace_list_dependency_edges`

Infers service-to-service dependency edges from Cloud Trace span parent/child relationships (scans up to 2000 traces over a configurable window).

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `lookback_hours` | no | Lookback from 1–720 hours (default: 168 = 7 days) |

**Returns:** Directed edges `(caller_service → callee_service)` with call counts, scanned-trace count, backend, and coverage fields. Complete trace views are requested so parent/child spans are present; the tool scans a bounded maximum of 2,000 traces. Treat `truncated: true` as incomplete coverage—the tool schema does not expose caller-controlled trace pagination.

---

## Prompt Examples

**Metric query**
> "Show me Cloud Run request error rate for project my-project over the last 30 minutes."

**Alert audit**
> "Which alert policies in project my-project are currently disabled?"

**SLO check**
> "List all SLOs in project my-project and flag any with a goal below 99.9%."

**Trace dependency graph**
> "Infer the service call graph from Cloud Trace for project my-project over the last 7 days."

**Metric discovery**
> "What Cloud Monitoring metrics are available for Cloud Run services?"

---

## Related Modules

| Module flag | Why you'd combine it |
|---|---|
| `logging` | Correlate metric anomalies with error log entries |
| `aura` | Aura Score is built on Cloud Monitoring metrics |
| `coverage` | Coverage analysis uses monitoring signal presence |
| `archgraph` | Architecture Graph uses trace edges for dependency inference |
| `cost` | Inspect the raw traffic metrics used to corroborate billing increases |
