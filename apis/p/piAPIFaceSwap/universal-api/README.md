# <img src="https://images.mindcloud.co/apps/icons/pi-api_1777066428604.png" alt="PiAPI/FaceSwap logo" width="28" height="28"> PiAPI/FaceSwap: Universal API

Create image, multi-face, and video face-swap tasks on PiAPI and track PiAPI task status through the provider's unified task and account endpoints.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/piAPIFaceSwap/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://piapi.ai
- **Vendor API docs:** https://piapi.ai/docs/doc-678694

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Info](actions/get-account-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/piAPIFaceSwap/actions/get-account-info/run" \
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
| [Get Account Info](actions/get-account-info.md) | read | Retrieves account details from PiAPI/FaceSwap. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Get Task](actions/get-task.md) | read | Retrieves a task from PiAPI/FaceSwap by ID. |
| [Image Faceswap](actions/image-faceswap.md) | create | Creates an image faceswap task in PiAPI/FaceSwap. |
| [List Active Tasks](actions/list-active-tasks.md) | read | Retrieves active task counts from PiAPI/FaceSwap. |
| [List User Task History](actions/list-user-task-history.md) | read | Retrieves user task history from PiAPI/FaceSwap. |
| [Multi Faceswap](actions/multi-faceswap.md) | create | Creates a multi-face faceswap task in PiAPI/FaceSwap. |
| [Video Faceswap](actions/video-faceswap.md) | create | Creates a video faceswap task in PiAPI/FaceSwap. |

