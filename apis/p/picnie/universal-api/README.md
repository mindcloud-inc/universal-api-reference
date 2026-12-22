# <img src="https://images.mindcloud.co/apps/icons/picnie_1774644402807.png" alt="Picnie logo" width="28" height="28"> Picnie: Universal API

Create, edit, and automate image and PDF assets

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/picnie/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://picnie.com
- **Vendor API docs:** https://docs.picnie.com/api-reference/api-overview-rl61

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Template](actions/get-template.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/picnie/actions/get-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "templateId": "2075"
  }
}'
```

## Actions (18)

### Asset

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Asset](actions/upload-asset.md) | create | Uploads an image asset to Picnie. |

### Image

| Action | Operation | Description |
| --- | --- | --- |
| [Add Image Watermark](actions/add-image-watermark.md) | create | Creates a watermarked image in Picnie using an image. |
| [Add Text Watermark](actions/add-text-watermark.md) | create | Creates a watermarked image in Picnie using text. |
| [Apply Image Filter](actions/apply-image-filter.md) | create | Creates a filtered image in Picnie. |
| [Compress Image](actions/compress-image.md) | create | Creates a compressed image in Picnie. |
| [Convert Image](actions/convert-image.md) | create | Creates a converted image in Picnie. |
| [Create Image](actions/create-image.md) | create | Creates an image in Picnie from a template. |
| [Crop Image](actions/crop-image.md) | create | Creates a cropped image in Picnie. |
| [Remove Background](actions/remove-background.md) | create | Creates a background-removed image in Picnie. |
| [Resize Image](actions/resize-image.md) | create | Creates a resized image in Picnie. |

### Image Collection

| Action | Operation | Description |
| --- | --- | --- |
| [Create Image Collection](actions/create-image-collection.md) | create | Creates an image collection in Picnie from a template. |

### Image Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get Image Metadata](actions/get-image-metadata.md) | read | Retrieves JPEG image metadata from Picnie. |

### Image Text

| Action | Operation | Description |
| --- | --- | --- |
| [Transcribe Image](actions/transcribe-image.md) | read | Retrieves OCR text from an image in Picnie. |

### Pdf

| Action | Operation | Description |
| --- | --- | --- |
| [Create PDF](actions/create-pdf.md) | create | Creates a PDF in Picnie from a template. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Picnie. |
| [List Projects](actions/list-projects.md) | read | Retrieves your project list from Picnie. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template](actions/get-template.md) | read | Retrieves a template and its fields from Picnie. |
| [List Templates](actions/list-templates.md) | read | Retrieves your template list from Picnie. |

