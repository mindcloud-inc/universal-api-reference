# <img src="https://images.mindcloud.co/apps/icons/watermark-removerio_1776783198534.png" alt="WatermarkRemover.io logo" width="28" height="28"> WatermarkRemover.io: Universal API

WatermarkRemover.io removes watermarks and related visual artifacts from images using PixelBin-powered transformation APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/watermarkRemoverio/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.watermarkremover.io
- **Vendor API docs:** https://www.pixelbin.io/docs/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check Object Size](actions/check-object-size.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/watermarkRemoverio/actions/check-object-size/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Check Object Size](actions/check-object-size.md) | read | Checks object size in a file with WatermarkRemover.io. |
| [Check Product Visibility](actions/check-product-visibility.md) | read | Checks product visibility in a file with WatermarkRemover.io. |
| [Count Objects](actions/count-objects.md) | read | Counts objects in a file with WatermarkRemover.io. |
| [Detect Background Type](actions/detect-background-type.md) | read | Detects background type in a file with WatermarkRemover.io. |
| [Detect Image Centering](actions/detect-image-centering.md) | read | Detects image centering in a file with WatermarkRemover.io. |
| [Detect NSFW](actions/detect-nsfw.md) | read | Detects NSFW content in a file with WatermarkRemover.io. |
| [Detect Number Plate](actions/detect-number-plate.md) | read | Detects a number plate in a file with WatermarkRemover.io. |
| [Detect Objects](actions/detect-objects.md) | read | Detects objects in a file with WatermarkRemover.io. |
| [Detect Watermarks](actions/detect-watermarks.md) | read | Detects watermarks in a file with WatermarkRemover.io. |
| [Erase Background](actions/erase-background.md) | read | Erases a file background in WatermarkRemover.io. |
| [Extract Text](actions/extract-text.md) | read | Extracts text from a file with WatermarkRemover.io. |
| [Generate AI Background](actions/generate-ai-background.md) | read | Generates an AI background for a file in WatermarkRemover.io. |
| [Generate AI Shadow](actions/generate-ai-shadow.md) | read | Generates an AI shadow for a file in WatermarkRemover.io. |
| [Intelligent Crop](actions/intelligent-crop.md) | read | Crops a file intelligently in WatermarkRemover.io. |
| [Remove Image Artifacts](actions/remove-image-artifacts.md) | read | Removes image artifacts in WatermarkRemover.io. |
| [Remove Logo Watermark](actions/remove-logo-watermark.md) | read | Removes logo watermarks from a file in WatermarkRemover.io. |
| [Remove PDF Watermark](actions/remove-pdf-watermark.md) | read | Removes a watermark from a PDF in WatermarkRemover.io. |
| [Remove Text Watermark](actions/remove-text-watermark.md) | read | Removes text watermarks from a file in WatermarkRemover.io. |
| [Remove Watermark](actions/remove-watermark.md) | read | Removes a watermark from a file in WatermarkRemover.io. |
| [Remove Watermark In Regions](actions/remove-watermark-in-regions.md) | read | Removes watermarks from selected regions in WatermarkRemover.io. |
| [Tag Product Image](actions/tag-product-image.md) | read | Tags a product image with WatermarkRemover.io. |
| [Tag Product View](actions/tag-product-view.md) | read | Tags a product view with WatermarkRemover.io. |
| [Upload Image From URL](actions/upload-image-from-url.md) | create | Uploads an image to WatermarkRemover.io from a URL. |
| [Upscale Image](actions/upscale-image.md) | read | Upscales an image in WatermarkRemover.io. |

