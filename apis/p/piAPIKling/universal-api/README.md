# <img src="https://images.mindcloud.co/apps/icons/pi-api_1777067508469.png" alt="PiAPI/Kling logo" width="28" height="28"> PiAPI/Kling: Universal API

Create and manage PiAPI Kling video, audio, avatar, motion-control, effects, and try-on tasks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/piAPIKling/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://piapi.ai
- **Vendor API docs:** https://piapi.ai/docs/kling-api/create-task

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Info](actions/get-account-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/piAPIKling/actions/get-account-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (17)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Info](actions/get-account-info.md) | read |  |

### Cancellation

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Task](actions/cancel-task.md) | delete |  |
| [Cancel Tasks Before Timestamp](actions/cancel-tasks-before-timestamp.md) | delete |  |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Avatar Video](actions/generate-avatar-video.md) | create |  |
| [Generate Effects Video](actions/generate-effects-video.md) | create |  |
| [Generate Elements Video](actions/generate-elements-video.md) | create |  |
| [Generate Motion Control Video](actions/generate-motion-control-video.md) | create |  |
| [Generate Omni Video](actions/generate-omni-video.md) | create |  |
| [Generate Sound](actions/generate-sound.md) | create |  |
| [Generate Turbo Video](actions/generate-turbo-video.md) | create |  |
| [Generate Video from Image](actions/generate-video-from-image.md) | create |  |
| [Generate Video from Text](actions/generate-video-from-text.md) | create |  |
| [Generate Virtual Try-On](actions/generate-virtual-try-on.md) | create |  |
| [Get Task](actions/get-task.md) | read |  |
| [Lip Sync Video](actions/lip-sync-video.md) | create |  |
| [List Active Tasks](actions/list-active-tasks.md) | read |  |

### Task History

| Action | Operation | Description |
| --- | --- | --- |
| [List User Task History](actions/list-user-task-history.md) | read |  |

