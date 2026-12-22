# <img src="https://images.mindcloud.co/apps/icons/nutrient-document-web-services-api_1774905184989.png" alt="Nutrient Document Web Services logo" width="28" height="28"> Nutrient Document Web Services: Universal API

Cloud-based document processing APIs for PDF generation, conversion, OCR, redaction, signing, and extraction.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/nutrientDocumentWebServicesAPI/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.nutrient.io/api/
- **Vendor API docs:** https://www.nutrient.io/api/reference/public/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Analyze Build Request](actions/analyze-build-request.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nutrientDocumentWebServicesAPI/actions/analyze-build-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "parts[]": [
      {}
    ]
  }
}'
```

## Actions (13)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Information](actions/get-account-information.md) | read | Retrieves account information from Nutrient Document Web Services API. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Add Watermark](actions/add-watermark.md) | update | Updates a document with watermarks in Nutrient Document Web Services API. |
| [AI Redact Sensitive Information](actions/ai-redact-sensitive-information.md) | update | Updates a document by redacting sensitive information in Nutrient Document Web Services API. |
| [Analyze Build Request](actions/analyze-build-request.md) | read | Analyzes a document build request in Nutrient Document Web Services API. |
| [Build Document](actions/build-document.md) | create | Creates a processed document in Nutrient Document Web Services API. |
| [Convert HTML to PDF](actions/convert-html-to-pdf.md) | create | Creates a PDF document from HTML in Nutrient Document Web Services API. |
| [Convert to PDF](actions/convert-to-pdf.md) | create | Creates a PDF document in Nutrient Document Web Services API. |
| [Digitally Sign PDF](actions/digitally-sign-pdf.md) | update | Updates a PDF document with a digital signature in Nutrient Document Web Services API. |
| [PDF/UA Auto-Tagging](actions/pdf-ua-auto-tagging.md) | create | Creates a PDF/UA document in Nutrient Document Web Services API. |
| [Perform OCR](actions/perform-ocr.md) | create | Creates a searchable document with OCR in Nutrient Document Web Services API. |
| [Redact Documents](actions/redact-documents.md) | update | Updates a document with redactions in Nutrient Document Web Services API. |

### Token

| Action | Operation | Description |
| --- | --- | --- |
| [Generate API Token](actions/generate-api-token.md) | create | Creates an API token in Nutrient Document Web Services API. |
| [Revoke API Token](actions/revoke-api-token.md) | delete | Deletes an API token from Nutrient Document Web Services API. |

