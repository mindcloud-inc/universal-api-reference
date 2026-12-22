# <img src="https://images.mindcloud.co/apps/icons/apify_1773335051928.png" alt="Apify logo" width="28" height="28"> Apify: Universal API

Connect Apify to list and manage actors, tasks, runs, datasets, key-value stores, request queues, webhooks, schedules, logs, and account data through the Apify API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/apify/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://apify.com
- **Vendor API docs:** https://docs.apify.com/api/v2

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Private User Data](actions/get-private-user-data.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/apify/actions/get-private-user-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Account Limit

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Limits](actions/get-account-limits.md) | read | Retrieves account limits from Apify. |

### Actor

| Action | Operation | Description |
| --- | --- | --- |
| [Get Actor](actions/get-actor.md) | read | Retrieves an actor from Apify. |
| [List Actors](actions/list-actors.md) | read | Retrieves actors from Apify. |

### Actor Build

| Action | Operation | Description |
| --- | --- | --- |
| [Get Actor Build](actions/get-actor-build.md) | read | Retrieves an actor build from Apify. |
| [List Actor Builds](actions/list-actor-builds.md) | read | Retrieves actor builds for an Apify actor. |

### Actor Run

| Action | Operation | Description |
| --- | --- | --- |
| [Get Actor Run](actions/get-actor-run.md) | read | Retrieves an actor run from Apify. |
| [Get Last Actor Run](actions/get-last-actor-run.md) | read | Retrieves the last run for an Apify actor. |
| [List Actor Runs](actions/list-actor-runs.md) | read | Retrieves actor runs for an Apify actor. |

### Actor Task

| Action | Operation | Description |
| --- | --- | --- |
| [Get Actor Task](actions/get-actor-task.md) | read | Retrieves an actor task from Apify. |
| [List Actor Tasks](actions/list-actor-tasks.md) | read | Retrieves actor tasks from Apify. |

### Actor Task Input

| Action | Operation | Description |
| --- | --- | --- |
| [Get Actor Task Input](actions/get-actor-task-input.md) | read | Retrieves input for an Apify actor task. |

### Actor Version

| Action | Operation | Description |
| --- | --- | --- |
| [List Actor Versions](actions/list-actor-versions.md) | read | Retrieves actor versions for an Apify actor. |

### Dataset

| Action | Operation | Description |
| --- | --- | --- |
| [Get Dataset](actions/get-dataset.md) | read | Retrieves a dataset from Apify. |
| [List Datasets](actions/list-datasets.md) | read | Retrieves datasets from Apify. |

### Dataset Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Dataset Items](actions/get-dataset-items.md) | read | Retrieves items from an Apify dataset. |

### Dataset Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Dataset Statistics](actions/get-dataset-statistics.md) | read | Retrieves statistics for an Apify dataset. |

### Key-value Store

| Action | Operation | Description |
| --- | --- | --- |
| [Get Key-Value Store](actions/get-key-value-store.md) | read | Retrieves a key-value store from Apify. |
| [List Key-Value Stores](actions/list-key-value-stores.md) | read | Retrieves key-value stores from Apify. |

### Monthly Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Monthly Usage](actions/get-monthly-usage.md) | read | Retrieves monthly usage from Apify. |

### Request Queue

| Action | Operation | Description |
| --- | --- | --- |
| [Get Request Queue](actions/get-request-queue.md) | read | Retrieves a request queue from Apify. |
| [List Request Queues](actions/list-request-queues.md) | read | Retrieves request queues from Apify. |

### Task Run

| Action | Operation | Description |
| --- | --- | --- |
| [Get Last Actor Task Run](actions/get-last-actor-task-run.md) | read | Retrieves the last run for an Apify actor task. |
| [List Actor Task Runs](actions/list-actor-task-runs.md) | read | Retrieves runs for an Apify actor task. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Private User Data](actions/get-private-user-data.md) | read | Retrieves private user data from Apify. |

