# <img src="https://images.mindcloud.co/apps/icons/acebbb54-2383-493a-8802-69afc69d02fb-0_1776270990129.png" alt="Glam AI logo" width="28" height="28"> Glam AI: Universal API

Glam AI provides an AI-powered virtual try-on API for generating product try-on images from source and product images, plus supporting metadata such as available filters.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/glamAI/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.glam.ai
- **Vendor API docs:** https://glam-ai.readme.io/reference/welcome

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Filters](actions/get-filters.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/glamAI/actions/get-filters/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Filter

| Action | Operation | Description |
| --- | --- | --- |
| [Get Filters](actions/get-filters.md) | read | Retrieves available filters from Glam AI. |

### Generation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Generation](actions/create-generation.md) | create | Creates an image generation in Glam AI. |

### Generation Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Generation Result](actions/get-generation-result.md) | read | Retrieves an image generation result from Glam AI. |

### Try-on Generation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Try-On Generation](actions/create-try-on-generation.md) | create | Creates a try-on generation in Glam AI. |

### Try-on Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Try-On Result](actions/get-try-on-result.md) | read | Retrieves a try-on result from Glam AI. |

### Uploaded Image

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Image](actions/upload-image.md) | create | Uploads an image to Glam AI. |

