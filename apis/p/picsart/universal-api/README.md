# <img src="https://images.mindcloud.co/apps/icons/picsart_1775742909496.png" alt="Picsart logo" width="28" height="28"> Picsart: Universal API

Create, edit, and transform images with AI

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/picsart/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://picsart.io
- **Vendor API docs:** https://docs.picsart.io/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Credits Balance](actions/get-credits-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/picsart/actions/get-credits-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Ai Effect

| Action | Operation | Description |
| --- | --- | --- |
| [Get AI Effect Names](actions/get-ai-effect-names.md) | read | Retrieves supported AI effect names from Picsart. |

### Background Removal

| Action | Operation | Description |
| --- | --- | --- |
| [Remove Background](actions/remove-background.md) | create | Creates a background-removed image in Picsart. |

### Blend

| Action | Operation | Description |
| --- | --- | --- |
| [Blend Images](actions/blend-images.md) | create | Creates a blended image in Picsart. |

### Color Transfer

| Action | Operation | Description |
| --- | --- | --- |
| [Transfer Image Colors](actions/transfer-image-colors.md) | create | Creates an image with transferred colors in Picsart. |

### Credits Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credits Balance](actions/get-credits-balance.md) | read | Retrieves your remaining Picsart credits balance. |

### Effect

| Action | Operation | Description |
| --- | --- | --- |
| [Get Effect Names](actions/get-effect-names.md) | read | Retrieves supported effect names from Picsart. |

### Image Adjustment

| Action | Operation | Description |
| --- | --- | --- |
| [Adjust Image](actions/adjust-image.md) | create | Creates an adjusted image in Picsart. |

### Image Edit

| Action | Operation | Description |
| --- | --- | --- |
| [Edit Image](actions/edit-image.md) | create | Creates an edited image in Picsart. |

### Style Transfer

| Action | Operation | Description |
| --- | --- | --- |
| [Transfer Image Style](actions/transfer-image-style.md) | create | Creates an image with transferred style in Picsart. |

### Upscale

| Action | Operation | Description |
| --- | --- | --- |
| [Upscale Image](actions/upscale-image.md) | create | Creates an upscaled image in Picsart. |

### Vectorizer

| Action | Operation | Description |
| --- | --- | --- |
| [Vectorize Image](actions/vectorize-image.md) | create | Creates an SVG image from a raster image in Picsart. |

