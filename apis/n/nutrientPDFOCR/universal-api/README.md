# <img src="https://images.mindcloud.co/apps/icons/favicon-www-nutrient-io-48x48_1777546917656.png" alt="Nutrient - PDF OCR logo" width="28" height="28"> Nutrient - PDF OCR: Universal API

Extract text from scanned PDFs and images by creating searchable PDF outputs with Nutrient DWS Processor OCR.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/nutrientPDFOCR/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.nutrient.io
- **Vendor API docs:** https://www.nutrient.io/guides/dws-processor/tools-and-api/pdf-ocr-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [OCR Document](actions/ocr-document.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nutrientPDFOCR/actions/ocr-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "file": "Upload a scanned PDF or image file",
    "data.language": "english"
  }
}'
```

## Actions (1)

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [OCR Document](actions/ocr-document.md) | read | Retrieves a searchable PDF from Nutrient using OCR. |

