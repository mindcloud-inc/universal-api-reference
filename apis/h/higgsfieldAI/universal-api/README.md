# <img src="https://images.mindcloud.co/apps/icons/higgsfield-ai_1776104343644.png" alt="Higgsfield AI logo" width="28" height="28"> Higgsfield AI: Universal API

Generate and manage AI images and videos with Higgsfield's unified model API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/higgsfieldAI/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://cloud.higgsfield.ai
- **Vendor API docs:** https://docs.higgsfield.ai/how-to/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Request Status](actions/get-request-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/higgsfieldAI/actions/get-request-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "requestId": "string"
  }
}'
```

## Actions (9)

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Generate File Upload URL](actions/generate-file-upload-url.md) | create |  |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Pending Request](actions/cancel-pending-request.md) | update | Cancels a pending generation request in Higgsfield AI. |
| [Generate Image with Seedream v4](actions/generate-image-with-seedream-v4.md) | create |  |
| [Generate Image with Soul Standard](actions/generate-image-with-soul-standard.md) | create | Creates an image with Soul Standard in Higgsfield AI. |
| [Generate Video with DoP Standard](actions/generate-video-with-dop-standard.md) | create | Creates a video with DoP Standard in Higgsfield AI. |
| [Generate Video with Kling 2.1 Pro](actions/generate-video-with-kling21-pro.md) | create | Creates a video with Kling 2.1 Pro in Higgsfield AI. |
| [Generate Video with Seedance 1.0 Pro](actions/generate-video-with-seedance10-pro.md) | create | Creates a video with Seedance 1.0 Pro in Higgsfield AI. |
| [Get Request Status](actions/get-request-status.md) | read | Retrieves a generation request status from Higgsfield AI. |
| [Submit Generation Request](actions/submit-generation-request.md) | create | Submits a generation request to Higgsfield AI. |

