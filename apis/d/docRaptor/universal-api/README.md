# <img src="https://images.mindcloud.co/apps/icons/docraptor-icon_1778011576702.png" alt="DocRaptor logo" width="28" height="28"> DocRaptor: Universal API

DocRaptor converts HTML into PDF, XLS, and XLSX documents through a REST API, including synchronous, asynchronous, and hosted document workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/docRaptor/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://docraptor.com
- **Vendor API docs:** https://docraptor.com/documentation/api/making_documents

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Documents](actions/list-documents.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docRaptor/actions/list-documents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (7)

### Async Document Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Async Document Status](actions/get-async-document-status.md) | read | Retrieves async document job status from DocRaptor. |

### Async Pdf Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create Async PDF from HTML Content](actions/create-async-pdf-from-html-content.md) | create | Creates an async PDF in DocRaptor from HTML content. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [List Documents](actions/list-documents.md) | read | Retrieves paginated document records from DocRaptor. |

### Ip Address

| Action | Operation | Description |
| --- | --- | --- |
| [List DocRaptor IP Addresses](actions/list-docraptor-ip-addresses.md) | read | Retrieves the current DocRaptor IP addresses. |

### Pdf Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create PDF from HTML Content](actions/create-pdf-from-html-content.md) | create | Creates a PDF in DocRaptor from HTML content. |
| [Create PDF from URL](actions/create-pdf-from-url.md) | create | Creates a PDF in DocRaptor from a URL. |

### Xlsx Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create XLSX from HTML Content](actions/create-xlsx-from-html-content.md) | create | Creates an XLSX document in DocRaptor from HTML content. |

