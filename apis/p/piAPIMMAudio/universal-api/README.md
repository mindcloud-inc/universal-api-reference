# <img src="https://images.mindcloud.co/apps/icons/pi-apiqwen-1776105815736_1776109602760.png" alt="PiAPI/MMAudio logo" width="28" height="28"> PiAPI/MMAudio: Universal API

Generate audio from video and track PiAPI MMAudio tasks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/piAPIMMAudio/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://piapi.ai
- **Vendor API docs:** https://piapi.ai/docs/quickstart

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Task](actions/get-task.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/piAPIMMAudio/actions/get-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskId": "task identifier returned by Generate Audio"
  }
}'
```

## Actions (2)

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Audio](actions/generate-audio.md) | create | Creates an MMAudio audio generation task in PiAPI/MMAudio. |
| [Get Task](actions/get-task.md) | read | Retrieves an MMAudio task from PiAPI/MMAudio. |

