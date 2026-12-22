# <img src="https://images.mindcloud.co/apps/icons/changephotos_1776869613814.png" alt="change.photos logo" width="28" height="28"> change.photos: Universal API

change.photos is an API for transforming images at scale, including resizing, conversion, compression, rotation, flipping, grayscale, blur, sharpening, quality adjustment, and tint operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/changephotos/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.change.photos
- **Vendor API docs:** https://www.change.photos/api-docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Adjust Image Quality](actions/adjust-image-quality.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/changephotos/actions/adjust-image-quality/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com/photo.jpg",
    "quality": "80"
  }
}'
```

## Actions (12)

### Image

| Action | Operation | Description |
| --- | --- | --- |
| [Adjust Image Quality](actions/adjust-image-quality.md) | create | Creates an image with adjusted quality in change.photos. |
| [Blur Image](actions/blur-image.md) | create | Creates a blurred image in change.photos. |
| [Compress Image](actions/compress-image.md) | create | Creates a compressed image in change.photos. |
| [Convert Image Format](actions/convert-image-format.md) | create | Creates an image in a new format in change.photos. |
| [Flip Image Horizontally](actions/flip-image-horizontally.md) | create | Creates a horizontally flipped image in change.photos. |
| [Flip Image Vertically](actions/flip-image-vertically.md) | create | Creates a vertically flipped image in change.photos. |
| [Grayscale Image](actions/grayscale-image.md) | create | Creates a grayscale image in change.photos. |
| [Resize Image](actions/resize-image.md) | create | Creates a resized image in change.photos. |
| [Rotate Image](actions/rotate-image.md) | create | Creates a rotated image in change.photos. |
| [Sharpen Image](actions/sharpen-image.md) | create | Creates a sharpened image in change.photos. |
| [Tint Image](actions/tint-image.md) | create | Creates a tinted image in change.photos. |
| [Transform Image](actions/transform-image.md) | create | Creates a transformed image in change.photos. |

