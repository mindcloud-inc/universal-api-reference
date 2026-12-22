# <img src="https://images.mindcloud.co/apps/icons/pi-apiwanx_1776108623390.png" alt="PiAPI/Wanx logo" width="28" height="28"> PiAPI/Wanx: Universal API

Generate WanX videos and retrieve task results

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/piAPIWanx/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://piapi.ai
- **Vendor API docs:** https://piapi.ai/docs/wanx-api/create-task

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Info](actions/get-account-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/piAPIWanx/actions/get-account-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Info](actions/get-account-info.md) | read | Retrieves account info from PiAPI/Wanx. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Image to Video with Camera Control](actions/create-image-to-video-control-camera.md) | create | Creates a camera-controlled video task in PiAPI/Wanx. |
| [Create Image to Video with Keyframes](actions/create-image-to-video-keyframe.md) | create | Creates a keyframed image-to-video task in PiAPI/Wanx. |
| [Create Image to Video (Wan 2.2)](actions/create-image-to-video-wan22.md) | create | Creates an image-to-video task in PiAPI/Wanx. |
| [Create Image to Video (14B)](actions/create-image-to-video14b.md) | create | Creates an image-to-video task in PiAPI/Wanx. |
| [Create Image to Video with LoRA](actions/create-image-to-video14b-lora.md) | create | Creates a LoRA image-to-video task in PiAPI/Wanx. |
| [Create Text to Video (Wan 2.2)](actions/create-text-to-video-wan22.md) | create | Creates a text-to-video task in PiAPI/Wanx. |
| [Create Text to Video (1.3B)](actions/create-text-to-video13b.md) | create | Creates a text-to-video task in PiAPI/Wanx. |
| [Create Text to Video (14B)](actions/create-text-to-video14b.md) | create | Creates a text-to-video task in PiAPI/Wanx. |
| [Create Text to Video with LoRA](actions/create-text-to-video14b-lora.md) | create | Creates a LoRA text-to-video task in PiAPI/Wanx. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from PiAPI/Wanx by ID. |

