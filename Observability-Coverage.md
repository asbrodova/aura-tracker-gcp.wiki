# Module: Observability Coverage

**Module flag:** `coverage`
**Enabled by default:** yes

---

## Overview

The Observability Coverage module scores each discovered Cloud Run service on how completely it is covered by observability signals: metrics, traces, logs, and alert policies. Use it to find blind spots and prioritize instrumentation investment.

---

## Enable This Module

```bash
GCP_PROJECT_ID=my-project ./aura-tracker-gcp --modules coverage
```

---

## Required GCP APIs

```bash
gcloud services enable monitoring.googleapis.com cloudtrace.googleapis.com logging.googleapis.com
```

---

## Required IAM Permissions

| Role | Tools that need it |
|------|--------------------|
| `roles/monitoring.viewer` | Metrics and alert policy checks |
| `roles/cloudtrace.user` | Trace presence check |
| `roles/logging.viewer` | Log presence check |

---

## Tools

### `gcp_observability_coverage`

Computes an observability coverage score (0.0–1.0) for each compute node in the project.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |

**Coverage score formula:**

| Signal | Weight |
|--------|--------|
| Metrics present | 0.35 |
| Traces present | 0.35 |
| Logs present | 0.20 |
| Alert policy present | 0.10 |
| OpenTelemetry sidecar (bonus) | +0.10 |

**Returns:** Per-service coverage score and which signals are present, absent, or unavailable. `unavailable_signals` distinguishes API denial/failure/truncation from a proven lack of telemetry, and top-level `warnings` explains incomplete Cloud Run, trace, metric, log, or alert-policy collection. Recommendations are generated only for proven gaps; an unavailable signal is never advertised as missing instrumentation.

---

## Prompt Examples

**Full coverage report**
> "Run an observability coverage analysis for project my-project and show me which services have the biggest gaps."

**Trace gap**
> "Which Cloud Run services in project my-project have no trace data?"

**Alert gap**
> "Which compute nodes in project my-project have no alert policy configured?"

**Cost estimate**
> "What would it cost to enable Cloud Trace on all the Cloud Run services currently missing it in project my-project?"

---

## Related Modules

| Module flag | Why you'd combine it |
|---|---|
| `monitoring` | Inspect or create the alert policies filling coverage gaps |
| `cloudrun` | Get service details for nodes flagged as under-covered |
| `aura` | Aura Score complements coverage — health vs. observability completeness |
