# <img src="https://images.mindcloud.co/apps/icons/favicon-docs-docutray-com-48x48_1776089082903.png" alt="Docutray logo" width="28" height="28"> Docutray: Universal API

Convert, identify, and manage documents and knowledge bases

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/docutray/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 27
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://docutray.com
- **Vendor API docs:** https://docs.docutray.com/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Document Types](actions/list-document-types.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docutray/actions/list-document-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (27)

### Conversion

| Action | Operation | Description |
| --- | --- | --- |
| [Start Document Conversion](actions/convert-document-async.md) | create |  |

### Conversion Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Conversion Status](actions/get-conversion-status.md) | read |  |

### Converted Document

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Document](actions/convert-document.md) | create |  |

### Document Type

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document Type](actions/create-document-type.md) | create |  |
| [Get Document Type](actions/get-document-type.md) | read |  |
| [List Document Types](actions/list-document-types.md) | read |  |
| [Update Document Type](actions/update-document-type.md) | update |  |

### Document Type Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Document Type](actions/validate-document.md) | read |  |

### Identification

| Action | Operation | Description |
| --- | --- | --- |
| [Start Document Identification](actions/identify-document-async.md) | create |  |

### Identification Result

| Action | Operation | Description |
| --- | --- | --- |
| [Identify Document](actions/identify-document.md) | create |  |

### Identification Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Identification Status](actions/get-identification-status.md) | read |  |

### Knowledge Base

| Action | Operation | Description |
| --- | --- | --- |
| [Create Knowledge Base](actions/create-knowledge-base.md) | create |  |
| [Delete Knowledge Base](actions/delete-knowledge-base.md) | delete |  |
| [Get Knowledge Base](actions/get-knowledge-base.md) | read |  |
| [List Knowledge Bases](actions/list-knowledge-bases.md) | read |  |
| [Update Knowledge Base](actions/update-knowledge-base.md) | update |  |

### Knowledge Base Document

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Upload Knowledge Base Documents](actions/bulk-upload-knowledge-base-documents.md) | create |  |
| [Delete Knowledge Base Document](actions/delete-knowledge-base-document.md) | delete |  |
| [Get Knowledge Base Document](actions/get-knowledge-base-document.md) | read |  |
| [List Knowledge Base Documents](actions/list-knowledge-base-documents.md) | read |  |
| [Update Knowledge Base Document](actions/update-knowledge-base-document.md) | update |  |
| [Upload Knowledge Base Document](actions/upload-knowledge-base-document.md) | create |  |

### Knowledge Base Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Advanced Search Knowledge Base](actions/search-knowledge-base.md) | read |  |
| [Search Knowledge Base](actions/search-knowledge-base-get.md) | read |  |

### Knowledge Base Sync

| Action | Operation | Description |
| --- | --- | --- |
| [Sync Knowledge Base](actions/sync-knowledge-base.md) | create |  |

### Step Execution

| Action | Operation | Description |
| --- | --- | --- |
| [Start Step Execution](actions/execute-step-async.md) | create |  |

### Step Execution Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Step Execution Status](actions/get-step-execution-status.md) | read |  |

