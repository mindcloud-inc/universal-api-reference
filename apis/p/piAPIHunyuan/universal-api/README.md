# <img src="https://images.mindcloud.co/apps/icons/pi-api_1777067121385.png" alt="PiAPI/Hunyuan logo" width="28" height="28"> PiAPI/Hunyuan: Universal API

Generate Hunyuan videos and monitor PiAPI task status

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/piAPIHunyuan/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://piapi.ai/hunyuan
- **Vendor API docs:** https://piapi.ai/docs/hunyuan-video/txt2video-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Info](actions/get-account-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/piAPIHunyuan/actions/get-account-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (9)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Info](actions/get-account-info.md) | read |  |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [List Active Tasks](actions/list-active-tasks.md) | read |  |
| [List User Task History](actions/list-user-task-history.md) | read |  |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Fast Text to Video Task](actions/create-fast-text-to-video-task.md) | create |  |
| [Create Image to Video (Concat) Task](actions/create-image-to-video-concat-task.md) | create |  |
| [Create Image to Video (Replace) Task](actions/create-image-to-video-replace-task.md) | create |  |
| [Create Text to Video Task](actions/create-text-to-video-task.md) | create |  |
| [Create Text to Video with LoRA Task](actions/create-text-to-video-with-lo-ra-task.md) | create |  |
| [Get Task](actions/get-task.md) | read |  |

