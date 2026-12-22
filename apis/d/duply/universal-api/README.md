# <img src="https://images.mindcloud.co/apps/icons/duply_1774896071871.png" alt="Duply logo" width="28" height="28"> Duply: Universal API

Generate images and videos from reusable templates

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/duply/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://duply.co/
- **Vendor API docs:** https://app.duply.co/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Usage](actions/get-usage.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/duply/actions/get-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Authentication

| Action | Operation | Description |
| --- | --- | --- |
| [Test Authentication](actions/test-authentication.md) | read | Tests the connected Duply API credentials. |

### Generated Image

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Image](actions/generate-image.md) | create | Creates a generated image from a Duply template. |
| [Get Generated Image Detail](actions/get-generated-image-detail.md) | read | Retrieves details for a generated image from Duply. |
| [List Generated Images](actions/list-generated-images.md) | read | Retrieves your generated images from Duply. |

### Generated Video

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Video](actions/generate-video.md) | create | Creates a generated video from a Duply template. |
| [Get Generated Video Detail](actions/get-generated-video-detail.md) | read | Retrieves details for a generated video from Duply. |
| [List Generated Videos](actions/list-generated-videos.md) | read | Retrieves your generated videos from Duply. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template Detail](actions/get-template-detail.md) | read | Retrieves details for a Duply template. |
| [List My Templates](actions/list-my-templates.md) | read | Retrieves your saved templates from Duply. |

### Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Usage](actions/get-usage.md) | read | Retrieves your current usage from Duply. |

