# <img src="https://images.mindcloud.co/apps/icons/joggai_1774986027639.png" alt="JoggAI logo" width="28" height="28"> JoggAI: Universal API

Create AI avatar videos, templates, assets, and webhooks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/joggAI/latest
- **Category:** Marketing
- **Actions:** 32
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.jogg.ai
- **Vendor API docs:** https://docs.jogg.ai/api-reference/v2/QuickStart/GettingStarted

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Info](actions/get-user-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/joggAI/actions/get-user-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (32)

### Ai Script Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get AI Script Results](actions/get-ai-script-results.md) | read |  |

### Ai Script Task

| Action | Operation | Description |
| --- | --- | --- |
| [Generate AI Scripts](actions/generate-ai-scripts.md) | create |  |

### Asset

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Asset](actions/upload-asset.md) | create |  |

### Avatar

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Avatars](actions/list-custom-avatars.md) | read |  |
| [List Public Avatars](actions/list-public-avatars.md) | read |  |

### Avatar Video

| Action | Operation | Description |
| --- | --- | --- |
| [Create Video From Avatar](actions/create-video-from-avatar.md) | create |  |
| [Get Avatar Video Status](actions/get-avatar-video-status.md) | read |  |

### Language

| Action | Operation | Description |
| --- | --- | --- |
| [List Translation Target Languages](actions/list-translation-target-languages.md) | read |  |

### Lip Sync Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lip Sync Video Task](actions/create-lip-sync-video-task.md) | create |  |

### Motion

| Action | Operation | Description |
| --- | --- | --- |
| [Get Motion Status](actions/get-motion-status.md) | read |  |

### Music

| Action | Operation | Description |
| --- | --- | --- |
| [List Background Music](actions/list-background-music.md) | read |  |

### Photo

| Action | Operation | Description |
| --- | --- | --- |
| [Create Photo Avatar](actions/create-photo-avatar.md) | create |  |
| [Get Photo Avatar Status](actions/get-photo-avatar-status.md) | read |  |
| [List Photo Avatars](actions/list-photo-avatars.md) | read |  |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create |  |
| [Update Product](actions/update-product.md) | update |  |

### Product Video

| Action | Operation | Description |
| --- | --- | --- |
| [Create Video From Product](actions/create-video-from-product.md) | create |  |

### Quota

| Action | Operation | Description |
| --- | --- | --- |
| [Get Remaining Quota](actions/get-remaining-quota.md) | read |  |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template](actions/get-template.md) | read |  |
| [List Templates](actions/list-templates.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Info](actions/get-user-info.md) | read |  |

### Video

| Action | Operation | Description |
| --- | --- | --- |
| [Create Video with Template](actions/create-video-with-template.md) | create |  |
| [Get Template Video](actions/get-template-video.md) | read |  |

### Video Translation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Translation Status](actions/get-translation-status.md) | read |  |
| [Translate Video](actions/translate-video.md) | create |  |

### Visual Style

| Action | Operation | Description |
| --- | --- | --- |
| [List Visual Styles](actions/list-visual-styles.md) | read |  |

### Voice

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Voices](actions/list-custom-voices.md) | read |  |
| [List Voices](actions/list-voices.md) | read |  |

### Webhook Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Endpoint](actions/create-webhook-endpoint.md) | create |  |
| [Delete Webhook Endpoint](actions/delete-webhook-endpoint.md) | delete |  |
| [List Webhook Endpoints](actions/list-webhook-endpoints.md) | read |  |

### Webhook Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhook Events](actions/list-webhook-events.md) | read |  |

