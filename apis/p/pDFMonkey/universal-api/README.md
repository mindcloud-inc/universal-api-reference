# <img src="https://images.mindcloud.co/apps/icons/p-dfmonkey_1772836080659.png" alt="PDFMonkey logo" width="28" height="28"> PDFMonkey: Universal API

Generate PDFs, manage templates, preview documents, and automate delivery.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pDFMonkey/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://pdfmonkey.io
- **Vendor API docs:** https://pdfmonkey.io/docs/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pDFMonkey/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document](actions/create-document.md) | create | Creates a document asynchronously in PDFMonkey. |
| [Delete Document](actions/delete-document.md) | delete | Deletes an existing document from PDFMonkey. |
| [Get Document](actions/get-document.md) | read | Retrieves a document from PDFMonkey. |
| [Update Document](actions/update-document.md) | update | Updates an existing document in PDFMonkey. |

### Document Card

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Document Synchronously](actions/generate-document-synchronously.md) | create | Generates a document synchronously in PDFMonkey. |
| [Get Document Card](actions/get-document-card.md) | read | Retrieves a document card from PDFMonkey. |
| [List Documents](actions/list-documents.md) | read | Retrieves documents from PDFMonkey. |

### Document Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create | Creates a template in PDFMonkey. |
| [Delete Template](actions/delete-template.md) | delete | Deletes an existing template from PDFMonkey. |
| [Get Template](actions/get-template.md) | read | Retrieves a template from PDFMonkey. |
| [Update Template](actions/update-template.md) | update | Updates an existing template in PDFMonkey. |

### Document Template Card

| Action | Operation | Description |
| --- | --- | --- |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from PDFMonkey. |

### Pdf Engine

| Action | Operation | Description |
| --- | --- | --- |
| [List PDF Engines](actions/list-pdf-engines.md) | read | Retrieves PDF engines from PDFMonkey. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from PDFMonkey. |

