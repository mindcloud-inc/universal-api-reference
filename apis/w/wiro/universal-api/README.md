# <img src="https://images.mindcloud.co/apps/icons/android-icon-192x192_1775138132331.png" alt="Wiro logo" width="28" height="28"> Wiro: Universal API

Run Wiro AI models, inspect model schemas and pricing, manage task lifecycle, and upload files through the Wiro API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/wiro/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://wiro.ai
- **Vendor API docs:** https://wiro.ai/docs/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Explore Models](actions/explore-models.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wiro/actions/explore-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (8)

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Upload File](actions/upload-file.md) | create | Uploads a file to Wiro. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Task](actions/cancel-task.md) | update | Cancels a queued task in Wiro. |
| [Get Task](actions/get-task.md) | read | Retrieves the current status and output of a task from Wiro. |
| [Kill Task](actions/kill-task.md) | update | Kills a running task in Wiro. |
| [Run Model](actions/run-model.md) | create | Starts an AI model run in Wiro and returns a task ID. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Explore Models](actions/explore-models.md) | read | Retrieves curated AI model collections from Wiro. |
| [Get Model Schema](actions/get-model-schema.md) | read | Retrieves model parameters and details from Wiro. |
| [Search Models](actions/search-models.md) | read | Finds AI models in Wiro by keyword or category. |

