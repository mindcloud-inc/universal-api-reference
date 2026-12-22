# <img src="https://images.mindcloud.co/apps/icons/o-crspace_1775769139837.png" alt="OCRSpace logo" width="28" height="28"> OCRSpace: Universal API

OCRSpace: Extract text from images and PDFs

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/oCRSpace/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ocr.space/
- **Vendor API docs:** https://ocr.space/ocrapi

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Parse Image URL](actions/parse-image-url.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oCRSpace/actions/parse-image-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (17)

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create Searchable PDF From File](actions/create-searchable-pdf-from-file.md) | read |  |
| [Extract Tables From File](actions/extract-tables-from-file.md) | read |  |
| [Recognize Layout From File](actions/recognize-layout-from-file.md) | read |  |
| [Upload File With Overlay](actions/upload-file-with-overlay.md) | read |  |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Create Searchable PDF From Base64](actions/create-searchable-pdf-from-base64.md) | read |  |
| [Create Searchable PDF From URL](actions/create-searchable-pdf-from-url.md) | read |  |
| [Detect Language From URL](actions/detect-language-from-url.md) | read |  |
| [Extract Tables From Base64](actions/extract-tables-from-base64.md) | read |  |
| [Extract Tables From URL](actions/extract-tables-from-url.md) | read |  |
| [Parse Base64 Document](actions/parse-base64-document.md) | read |  |
| [Parse Base64 With Overlay](actions/parse-base64-with-overlay.md) | read |  |
| [Parse Image URL](actions/parse-image-url.md) | read |  |
| [Parse Image URL With Overlay](actions/parse-image-url-with-overlay.md) | read |  |
| [Parse URL Securely](actions/parse-url-securely.md) | read |  |
| [Recognize Layout From Base64](actions/recognize-layout-from-base64.md) | read |  |
| [Recognize Layout From URL](actions/recognize-layout-from-url.md) | read |  |
| [Upload File For OCR](actions/upload-file-for-ocr.md) | read |  |

