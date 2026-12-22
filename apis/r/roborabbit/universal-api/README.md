# <img src="https://images.mindcloud.co/apps/icons/roborabbit_1774295210696.png" alt="Roborabbit logo" width="28" height="28"> Roborabbit: Universal API

Run browser automation tasks and retrieve task outputs

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/roborabbit/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.roborabbit.com
- **Vendor API docs:** https://developers.roborabbit.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/roborabbit/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (8)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves account status and quota usage from Roborabbit. |

### Feed

| Action | Operation | Description |
| --- | --- | --- |
| [List Feeds](actions/list-feeds.md) | read | Retrieves custom task feeds from Roborabbit. |

### Run

| Action | Operation | Description |
| --- | --- | --- |
| [Create Run](actions/create-run.md) | create | Creates a new run for a Roborabbit task. |
| [List Runs](actions/list-runs.md) | read | Retrieves runs for a specific Roborabbit task. |
| [Retrieve Run](actions/retrieve-run.md) | read | Retrieves a run for a specific Roborabbit task. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [List Tasks](actions/list-tasks.md) | read | Retrieves browser automation tasks from Roborabbit. |
| [Retrieve Task](actions/retrieve-task.md) | read | Retrieves a browser automation task from Roborabbit. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Authorize](actions/authorize.md) | read |  |

