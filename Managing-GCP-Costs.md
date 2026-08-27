# Managing GCP Costs

Aura makes read requests to Google Cloud APIs and can optionally run BigQuery billing queries, write recommendation snapshots, or use Sensitive Data Protection. Every call remains subject to the current pricing, quotas, free allowances, and billing model of the target Google Cloud service. Do not assume a read-only operation is automatically free.

---

## Cost-Relevant Paths

| Aura capability | Google Cloud usage | Current pricing note |
|---|---|---|
| `monitoring`, `aura`, `archgraph`, `coverage`, and Monitoring-backed trace | Cloud Monitoring time-series reads | Since October 2, 2025, applicable read calls are billed by time series returned: the first 1 million per billing account each month are free, then $0.50 per million. Non-time-series read calls remain free. Check [Cloud Monitoring pricing](https://cloud.google.com/stackdriver/pricing#monitoring-pricing). |
| Trace-backed topology and coverage | Cloud Trace reads | Subject to the current [Cloud Trace pricing](https://cloud.google.com/trace/pricing) and quotas. |
| Aura, security enrichment, cost reasoning, and recommendation export | Recommender reads | Most recommendation types currently have no additional charge; premium recommendation types can be billed separately. Quotas depend on support level. Check [Recommender pricing](https://cloud.google.com/recommender/pricing). |
| `cost` | BigQuery query jobs | Opt-in only. An uncached explanation normally executes two dry-run-checked statements and is billed according to the query project's BigQuery pricing model. |
| `recommender_export` | Recommender reads plus BigQuery table creation/inserts | Opt-in mutation. Preview reads recommendations; confirmation can create the destination table and insert rows. |
| DLP anonymization mode | Sensitive Data Protection inspection | Opt-in. Charged according to inspected content and the current [Sensitive Data Protection pricing](https://cloud.google.com/sensitive-data-protection/pricing). Local anonymization mode does not call DLP. |
| Other service modules | Service-specific list/get APIs | Check the relevant service's current pricing and quota documentation. Conversational use is often low volume, but Aura does not guarantee zero cost. |

Recommender results used by Aura are cached in process memory for 12 hours. Complete cost explanations are cached for 15 minutes. The shared per-recommender quota gate serves valid cache hits, blocks uncached reads while a quota is exhausted, and reopens at the server-provided retry time or the applicable quota-window reset. Caches disappear when the Aura process stops.

---

## Control API Usage with `--modules`

Load only the capabilities required for the current task:

```bash
# Avoid Aura's Cloud Monitoring and Recommender fan-out
GCP_PROJECT_ID=my-project ./aura-tracker-gcp \
  --modules cloudrun,gke,pubsub,iam,storage

# Allow direct Monitoring questions without the Aura scoring workflow
GCP_PROJECT_ID=my-project ./aura-tracker-gcp \
  --modules cloudrun,monitoring

# Full zero-configuration tool surface
GCP_PROJECT_ID=my-project ./aura-tracker-gcp

# Cost reasoning is absent unless explicitly enabled and configured
GCP_PROJECT_ID=my-project \
COST_REASONING_ENABLED=true \
BILLING_EXPORT_DATASET=cloud_billing \
  ./aura-tracker-gcp --modules cost
```

Module selection reduces the clients and request paths Aura initializes. It does not change Google Cloud prices and does not narrow Aura's ADC OAuth scope; use least-privilege IAM to constrain access.

---

## Control Optional Features

```bash
# Disable Recommender calls inside Aura
RECOMMENDER_ENABLED=false GCP_PROJECT_ID=my-project ./aura-tracker-gcp

# Use local anonymization instead of the billable DLP mode
ANONYMIZE_ENABLED=true \
ANONYMIZE_CONFIG_PATH=anonymize.yaml \
GCP_PROJECT_ID=my-project \
  ./aura-tracker-gcp
# Set mode: local in anonymize.yaml.

# Lower the per-statement ceiling for cost reasoning to 1 GiB
COST_REASONING_ENABLED=true \
BILLING_EXPORT_DATASET=cloud_billing \
COST_QUERY_MAX_BYTES=1073741824 \
GCP_PROJECT_ID=my-project \
  ./aura-tracker-gcp --modules cost
```

---

## Cost Reasoning Query Safeguards

The `cost` module makes its BigQuery exposure visible and bounded:

- disabled by default;
- direct routing from the selected environment to its mapped billing source, with no cross-environment fallback;
- two fixed, parameterized statements per uncached analysis;
- a BigQuery dry run before each statement;
- rejection when the estimate exceeds `COST_QUERY_MAX_BYTES`;
- the same `maximumBytesBilled` ceiling on execution;
- partition-aware predicates, server-side aggregation/ranking, and bounded rows;
- a 15-minute in-process response cache keyed by the selected workload project and query inputs;
- `coverage.bytes_processed` in every completed analysis.

The default ceiling is 5 GiB **per statement**, not per complete tool call. An uncached successful explanation normally uses two statements, so choose a ceiling based on the export size and the query project's BigQuery pricing model. See [[Cost Reasoning|Cost-Reasoning#Query-and-Cost-Safeguards]].

---

## Budgets and Verification

Create a Cloud Billing budget using a threshold meaningful for the whole billing account or project. Budgets are not hard spending caps, and arbitrary dollar values are unlikely to fit every organization. Use your recent baseline and risk tolerance rather than copying a universal number.

For ongoing verification:

1. Review **Billing → Reports** by service and SKU after representative Aura usage.
2. Inspect Cloud Monitoring's `monitoring.googleapis.com/billing/time_series_billed_for_queries_count` metric to see billed time series returned by applicable read calls.
3. Read `coverage.bytes_processed` from `gcp_cost_explain` and compare it with the query project's BigQuery pricing model.
4. Revisit the linked Google Cloud pricing pages before a rollout or automated high-frequency use; pricing can change.

Repeated manual prompts are usually lower volume than scheduled automation. Measure the real project rather than relying on a fixed estimate based only on resource count.
