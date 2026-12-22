# <img src="https://images.mindcloud.co/apps/icons/id-zapb6wu-o-1773347381172_1773347400999.png" alt="Docparser logo" width="28" height="28"> Docparser: Universal API

Extract structured data from PDFs, images, and business documents with Docparser parsers and the Docparser API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/docparser/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://docparser.com/
- **Vendor API docs:** https://docparser.com/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Data Of Multiple Documents](actions/get-data-of-multiple-documents.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docparser/actions/get-data-of-multiple-documents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "parserId": "tiumtyrcddpn"
  }
}'
```

## Actions (19)

### Api Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [Ping](actions/ping.md) | read | Checks Docparser API authentication. |

### Document Parser

| Action | Operation | Description |
| --- | --- | --- |
| [List Document Parsers](actions/list-document-parsers.md) | read | Retrieves document parsers from Docparser. |

### Document Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Document Status](actions/get-document-status.md) | read | Retrieves status details for a Docparser document. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Document From URL](actions/fetch-document-from-url.md) | create | Fetches a document from a URL into a Docparser parser. |
| [Fetch Document From URL With Remote ID](actions/fetch-document-from-url-with-remote-id.md) | create | Fetches a document from a URL into a Docparser parser and assigns a remote ID. |
| [Re-Integrate Data](actions/re-integrate-data.md) | update | Schedules Docparser documents for re-integration. |
| [Re-Parse Data](actions/re-parse-data.md) | update | Schedules Docparser documents for re-parsing. |
| [Upload Document By Content](actions/upload-document-by-content.md) | create | Uploads document content to a Docparser parser. |
| [Upload Document By Content With Remote ID](actions/upload-document-by-content-with-remote-id.md) | create | Uploads document content to a Docparser parser and assigns a remote ID. |
| [Upload Document From Local Path](actions/upload-document-from-local-path.md) | create | Uploads a local document to a Docparser parser. |
| [Upload Document From Local Path With Remote ID](actions/upload-document-from-local-path-with-remote-id.md) | create | Uploads a local document to a Docparser parser and assigns a remote ID. |

### Parsed Document

| Action | Operation | Description |
| --- | --- | --- |
| [Get Data Of Multiple Documents](actions/get-data-of-multiple-documents.md) | read | Retrieves parsed data for multiple Docparser documents. |
| [Get Data Of Multiple Documents By Remote ID](actions/get-data-of-multiple-documents-by-remote-id.md) | read | Retrieves parsed data for Docparser documents by remote ID. |
| [Get Data Of One Document](actions/get-data-of-one-document.md) | read | Retrieves parsed data for one Docparser document. |
| [Get Data Of One Document Including Children](actions/get-data-of-one-document-including-children.md) | read | Retrieves parsed data for one Docparser document including child parser results. |
| [Get Flat Data Of Multiple Documents](actions/get-flat-data-of-multiple-documents.md) | read | Retrieves flat parsed data for multiple Docparser documents. |
| [Get Flat Data Of One Document](actions/get-flat-data-of-one-document.md) | read | Retrieves flat parsed data for one Docparser document. |
| [Get Sorted Data Of Multiple Documents](actions/get-sorted-data-of-multiple-documents.md) | read | Retrieves sorted parsed data for multiple Docparser documents. |

### Parser Model Layout

| Action | Operation | Description |
| --- | --- | --- |
| [List Parser Model Layouts](actions/list-parser-model-layouts.md) | read | Retrieves parser model layouts from Docparser. |

