# <img src="https://images.mindcloud.co/apps/icons/images-27_1774890673025.png" alt="BHuman logo" width="28" height="28"> BHuman: Universal API

BHuman public API for managing video instances, generation jobs, workspaces, and store resources.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bHuman/latest
- **Category:** Communication / Video Communications
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.bhuman.ai
- **Vendor API docs:** https://github.com/bhuman-ai/public_api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Workspaces](actions/list-workspaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bHuman/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Generated Video

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Video by Campaign](actions/generate-video-by-campaign.md) | create | Creates personalized videos from a campaign in BHuman. |
| [Generate Video by Instance](actions/generate-video-by-instance.md) | create | Creates personalized videos from a video instance in BHuman. |
| [Get Generated Video](actions/get-generated-video.md) | read | Retrieves a generated video from BHuman. |
| [List Generated Videos by Campaign](actions/list-generated-videos-by-campaign.md) | read | Retrieves generated videos for a campaign in BHuman. |
| [List Generated Videos by Instance](actions/list-generated-videos-by-instance.md) | read | Retrieves generated videos for a video instance in BHuman. |

### Store Product

| Action | Operation | Description |
| --- | --- | --- |
| [List Store Products](actions/list-store-products.md) | read | Retrieves available store products from BHuman. |
| [Use Store Product](actions/use-store-product.md) | create | Creates a video instance from a store product in BHuman. |

### Store Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Store Settings](actions/get-store-settings.md) | read | Retrieves store categories and tags from BHuman. |

### Video Instance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Video Instance](actions/get-video-instance.md) | read | Retrieves an AI Studio video instance from BHuman. |
| [List Video Instances](actions/list-video-instances.md) | read | Retrieves AI Studio video instances from BHuman. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves available account workspaces from BHuman. |

