# <img src="https://images.mindcloud.co/apps/icons/idq-p6wqff2-logos_1775069150591.jpeg" alt="LangChain logo" width="28" height="28"> LangChain: Universal API

LangSmith API by LangChain for traces, runs, datasets, experiments, feedback, and prompt repositories.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/langChain/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://smith.langchain.com
- **Vendor API docs:** https://api.smith.langchain.com/redoc

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Sessions](actions/list-sessions.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/langChain/actions/list-sessions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Dataset

| Action | Operation | Description |
| --- | --- | --- |
| [Create Dataset](actions/create-dataset.md) | create |  |
| [Get Dataset](actions/get-dataset.md) | read |  |
| [List Datasets](actions/list-datasets.md) | read |  |
| [Update Dataset](actions/update-dataset.md) | update |  |

### Example

| Action | Operation | Description |
| --- | --- | --- |
| [Count Examples](actions/count-examples.md) | read |  |
| [Create Example](actions/create-example.md) | create |  |
| [Get Example](actions/get-example.md) | read |  |
| [List Examples](actions/list-examples.md) | read |  |
| [Update Example](actions/update-example.md) | update |  |

### Feedback

| Action | Operation | Description |
| --- | --- | --- |
| [Create Feedback](actions/create-feedback.md) | create |  |
| [Get Feedback](actions/get-feedback.md) | read |  |
| [List Feedback](actions/list-feedback.md) | read |  |
| [Update Feedback](actions/update-feedback.md) | update |  |

### Run

| Action | Operation | Description |
| --- | --- | --- |
| [Create Run](actions/create-run.md) | create |  |
| [Get Run](actions/get-run.md) | read |  |
| [Get Run Stats](actions/get-run-stats.md) | read |  |
| [Ingest Runs Batch](actions/ingest-runs-batch.md) | create |  |
| [Query Runs](actions/query-runs.md) | read |  |
| [Update Run](actions/update-run.md) | update |  |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create Session](actions/create-session.md) | create |  |
| [Get Session](actions/get-session.md) | read |  |
| [Get Session Dashboard](actions/get-session-dashboard.md) | read |  |
| [List Sessions](actions/list-sessions.md) | read |  |
| [Update Session](actions/update-session.md) | update |  |

