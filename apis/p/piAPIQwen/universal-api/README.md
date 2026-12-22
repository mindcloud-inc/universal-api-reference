# <img src="https://images.mindcloud.co/apps/icons/pi-apiqwen_1776105815736.png" alt="PiAPI/Qwen logo" width="28" height="28"> PiAPI/Qwen: Universal API

Generate and edit images with Qwen and track tasks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/piAPIQwen/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://piapi.ai
- **Vendor API docs:** https://piapi.ai/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Task](actions/get-task.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/piAPIQwen/actions/get-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "task_id": "task-id"
  }
}'
```

## Actions (3)

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Image Edit Task](actions/create-image-edit-task.md) | create | Creates an image edit task in PiAPI/Qwen. |
| [Create Text to Image Task](actions/create-text-to-image-task.md) | create | Creates a text-to-image task in PiAPI/Qwen. |
| [Get Task](actions/get-task.md) | read | Retrieves task status details from PiAPI/Qwen. |

