# <img src="https://images.mindcloud.co/apps/icons/cross-service-solutions_1777314513419.png" alt="XSS PDF Solutions logo" width="28" height="28"> XSS PDF Solutions: Universal API

PDF document automation tools from Cross Service Solutions, including PDF merge, compression, conversion, protection, unlocking, metadata removal, flattening, and AI question answering.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/xSSPDFSolutions/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://login.cross-service-solutions.com
- **Vendor API docs:** https://learn.microsoft.com/en-us/connectors/xsspdfsolutionsinteg/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Ask PDF With AI](actions/ask-pdf-with-ai.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xSSPDFSolutions/actions/ask-pdf-with-ai/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "file": "Upload a PDF, or use the default sample PDF URL.",
    "questtext": "Ask a question about the PDF."
  }
}'
```

## Actions (8)

### Compressed Pdf

| Action | Operation | Description |
| --- | --- | --- |
| [Compress PDF](actions/compress-pdf.md) | create | Creates a compressed PDF in XSS PDF Solutions. |

### Converted Pdf

| Action | Operation | Description |
| --- | --- | --- |
| [Convert to PDF](actions/convert-to-pdf.md) | create | Creates a PDF in XSS PDF Solutions. |

### Flattened Pdf

| Action | Operation | Description |
| --- | --- | --- |
| [Flatten PDF](actions/flatten-pdf.md) | create | Creates a flattened PDF in XSS PDF Solutions. |

### Merged Pdf

| Action | Operation | Description |
| --- | --- | --- |
| [Merge Multiple PDFs](actions/merge-multiple-pd-fs.md) | create | Creates a merged PDF in XSS PDF Solutions. |

### Pdf Ai Question

| Action | Operation | Description |
| --- | --- | --- |
| [Ask PDF With AI](actions/ask-pdf-with-ai.md) | create | Creates answers from a PDF in XSS PDF Solutions. |

### Pdf Without Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Remove Metadata from PDF](actions/remove-metadata-from-pdf.md) | create | Creates a PDF without metadata in XSS PDF Solutions. |

### Protected Pdf

| Action | Operation | Description |
| --- | --- | --- |
| [Protect PDF](actions/protect-pdf.md) | create | Creates a protected PDF in XSS PDF Solutions. |

### Unlocked Pdf

| Action | Operation | Description |
| --- | --- | --- |
| [Unlock PDF](actions/unlock-pdf.md) | create | Creates an unlocked PDF in XSS PDF Solutions. |

