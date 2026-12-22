# <img src="https://images.mindcloud.co/apps/icons/pi-apiqwen-1776105815736_1776109594770.png" alt="PiAPI/NanoBanana logo" width="28" height="28"> PiAPI/NanoBanana: Universal API

Create and track PiAPI Nano Banana image generation tasks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/piAPINanoBanana/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://piapi.ai
- **Vendor API docs:** https://piapi.ai/docs/quickstart

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Info](actions/get-account-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/piAPINanoBanana/actions/get-account-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Service Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Info](actions/get-account-info.md) | read |  |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Gemini 2.5 Flash Image Task](actions/create-gemini25-flash-image-task.md) | create |  |
| [Create Nano Banana Pro Task](actions/create-nano-banana-pro-task.md) | create |  |
| [Create Nano Banana 2 Task](actions/create-nano-banana2-task.md) | create |  |
| [Get Task](actions/get-task.md) | read |  |
| [List Active Tasks](actions/list-active-tasks.md) | read |  |
| [List User Task History](actions/list-user-task-history.md) | read |  |

