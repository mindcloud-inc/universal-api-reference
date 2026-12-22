# <img src="https://images.mindcloud.co/apps/icons/encodian_1777477458627.jpeg" alt="Encodian - Image logo" width="28" height="28"> Encodian - Image: Universal API

Manipulate, transform, optimize, watermark, inspect, and extract text from images using Encodian Flowr Image actions.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/encodianImage/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.encodian.com/product/flowr/
- **Vendor API docs:** https://learn.microsoft.com/en-gb/connectors/encodianimage/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Image - Extract Metadata](actions/image-extract-metadata.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/encodianImage/actions/image-extract-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileContent": "string"
  }
}'
```

## Actions (15)

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Image - Add Image Watermark](actions/image-add-image-watermark.md) | create | Creates an image with an image watermark in Encodian - Image. |
| [Image - Add Text Watermark](actions/image-add-text-watermark.md) | create | Creates an image with a text watermark in Encodian - Image. |
| [Image - Clean Up Document](actions/image-clean-up-document.md) | create | Creates a cleaned-up document image in Encodian - Image. |
| [Image - Clean Up Photo](actions/image-clean-up-photo.md) | create | Creates a cleaned-up photo image in Encodian - Image. |
| [Image - Compress](actions/image-compress.md) | create | Creates a compressed image in Encodian - Image. |
| [Image - Convert Format](actions/image-convert-format.md) | create | Creates an image in a new format in Encodian - Image. |
| [Image - Convert to Grayscale](actions/image-convert-to-grayscale.md) | create | Creates a grayscale image in Encodian - Image. |
| [Image - Crop](actions/image-crop.md) | create | Creates a cropped image in Encodian - Image. |
| [Image - Extract Metadata](actions/image-extract-metadata.md) | read | Retrieves image metadata from Encodian - Image. |
| [Image - Extract Text](actions/image-extract-text.md) | read | Retrieves text from an image in Encodian - Image. |
| [Image - Flip](actions/image-flip.md) | create | Creates a flipped image in Encodian - Image. |
| [Image - Remove EXIF Tags](actions/image-remove-exif-tags.md) | create | Creates an image without EXIF tags in Encodian - Image. |
| [Image - Resize](actions/image-resize.md) | create | Creates a resized image in Encodian - Image. |
| [Image - Rotate](actions/image-rotate.md) | create | Creates a rotated image in Encodian - Image. |
| [Image - Rotate by EXIF Data](actions/image-rotate-by-exif-data.md) | create | Creates a JPG rotated by EXIF data in Encodian - Image. |

