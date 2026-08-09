# Recommender BigQuery Export

**Module flag:** `recommender_export`
**Enabled by default:** no

---

## Overview

`gcp_export_recommendations_to_bq` snapshots active Cloud Recommender findings into BigQuery through streaming inserts. It currently collects Cloud Run idle, Cloud SQL idle, and Cloud SQL over-provisioned recommendations across all locations.

This is a mutation: it may create the destination table and insert rows. It is registered only after explicit configuration and always uses the same two-step confirmation gate as GKE scaling and Cloud Run traffic changes.

This export is independent from [[Cost Reasoning]]. Cost reasoning reads the detailed Cloud Billing export; recommendation export writes operational recommendation records.

---

## Enable the Tool

Environment variables:

```bash
GCP_PROJECT_ID=my-project \
RECOMMENDER_ENABLED=true \
RECOMMENDER_BQ_EXPORT_ENABLED=true \
RECOMMENDER_BQ_EXPORT_DATASET=operations \
./aura-tracker-gcp
```

Or `~/.aura-tracker.yaml`:

```yaml
recommender_export:
  enabled: true
  dataset: operations
```

If `--modules` is present, include the opt-in module explicitly:

```bash
./aura-tracker-gcp --modules recommender_export
```

`RECOMMENDER_ENABLED=false` disables the Recommender client and is incompatible with executing this export.

---

## APIs and IAM

Enable Recommender and BigQuery APIs. The runtime identity needs permission to list the supported recommendations and, on the destination dataset, create a table and write rows. Prefer dataset-scoped BigQuery write access instead of a project-wide role.

The destination dataset must already exist. The tool creates the requested table when absent; it does not create datasets.

---

## Tool: `gcp_export_recommendations_to_bq`

| Parameter | Required | Description |
|-----------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `dataset` | conditional | Existing BigQuery dataset; optional when a configured default is present |
| `table` | no | Destination table; defaults to `gcp_recommendations` |
| `dry_run` | Step 1 | Set `true` to collect active recommendations and return a confirmation plan without creating a table or inserting rows |
| `confirm_plan_id` | Step 2 | Plan ID from the preview; executes the stored export request |

The preview returns the fully qualified table, `rows_planned`, `plan_id`, and ten-minute expiry. Confirmation returns `rows_inserted` and `exported_at`.

Rows contain:

- target resource name;
- recommender ID and classified subtype;
- recommendation description and priority;
- estimated monthly savings in USD;
- export timestamp.

---

## Retry and Duplicate Behavior

Dry-run performs Recommender reads only: it does not create the table or insert rows. During confirmed execution, streaming insert IDs are deterministically derived from the confirmation plan and recommendation identity. If an API failure releases a still-valid plan for retry, BigQuery can de-duplicate repeated rows from that execution.

A successful plan is consumed and cannot be replayed. Under authenticated SSE, another caller or MCP session cannot confirm the plan.

---

## Example

> "Preview an export of all active recommendations to the `operations.gcp_recommendations` table. Do not write anything until I confirm."

Review the returned row count and destination, then explicitly approve the `plan_id` if they are correct.

---

## Related Pages

- [[Safety & Cost Safeguards|Safety-and-Cost-Safeguards]]
- [[Security and Safety|Security-and-Safety#two-step-confirmation-flow]]
- [[Managing GCP Costs|Managing-GCP-Costs]]
- [[Configure Your Environment|Configure-Your-Environment]]
