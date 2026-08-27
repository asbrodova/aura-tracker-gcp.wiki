# Module: Pub/Sub

**Module flag:** `pubsub`
**Enabled by default:** yes

---

## Overview

The Pub/Sub module provides topic and subscription inventory with health signals. Use it to inspect subscription lag, unacknowledged message counts, dead-letter topics, and push endpoint configuration.

---

## Enable This Module

```bash
GCP_PROJECT_ID=my-project ./aura-tracker-gcp --modules pubsub
```

---

## Required GCP APIs

```bash
gcloud services enable pubsub.googleapis.com
gcloud services enable monitoring.googleapis.com
```

---

## Required IAM Permissions

| Role | Tools that need it |
|------|--------------------|
| `roles/pubsub.viewer` | All tools |
| `roles/monitoring.viewer` | Current backlog and oldest-unacked gauges for topic health |

---

## Tools

### `gcp_pubsub_list_topics`

Lists a bounded Pub/Sub topic inventory in the project.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |

**Returns:** Topic name, labels, bounded subscription count, `subscription_count_truncated`, and top-level `truncated`. Collection stops at 1,000 topics. Subscription counts come from one project-wide scan capped at 1,000 subscriptions, avoiding an unbounded per-topic fan-out; every potentially incomplete count is marked `subscription_count_truncated`.

---

### `gcp_pubsub_inspect_topic_health`

Fetches bounded subscription health metadata for a topic.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `topic_name` | yes | Topic name (short form or full resource name) |

**Returns:** Per-subscription delivery configuration and runtime health: `ack_deadline_seconds`, current `undelivered_messages`, `oldest_unacked_age`, `metrics_observed_at`, and `metrics_available`. Runtime lag comes from the newest bounded samples in a 10-minute Monitoring window; the acknowledgement deadline is not misreported as message age. At least 10,000 undelivered messages or a 5-minute oldest-unacked age is flagged. Missing/failed/truncated metrics are explicit issues. Subscription inspection stops at 1,000 items and records an issue when truncated.

---

### `gcp_pubsub_list_subscriptions`

Lists a bounded subscription inventory in the project.

**Parameters:**

| Name | Required | Description |
|------|----------|-------------|
| `project_id` | no | Environment alias or configured project ID; default environment when omitted |
| `topic_name` | no | Filter to subscriptions on a specific topic using its bare name |

**Returns:** Subscription name, topic, push endpoint, dead-letter topic, filter, and `truncated`. Collection stops at 1,000 subscriptions.

---

## Prompt Examples

**Inventory**
> "List all Pub/Sub topics in project my-project and their subscription counts."

**Lag detection**
> "Which Pub/Sub subscriptions in project my-project have more than 10,000 unacknowledged messages?"

**Dead-letter audit**
> "Which subscriptions do not have a dead-letter topic configured?"

**Push endpoint audit**
> "List all push subscriptions and their endpoint URLs — are any pointing to non-HTTPS endpoints?"

---

## Related Modules

| Module flag | Why you'd combine it |
|---|---|
| `eventarc` | See which Eventarc triggers use Pub/Sub as transport |
| `functions` | Find Cloud Functions triggered by these topics |
| `cloudrun` | Find Cloud Run services receiving push messages |
| `serverlessgraph` | Map topic→subscription→consumer edges in the event graph |
