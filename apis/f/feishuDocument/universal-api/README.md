# <img src="https://images.mindcloud.co/apps/icons/feishu-document_1776187446252.png" alt="Feishu Document logo" width="28" height="28"> Feishu Document: Universal API

Build, read, and inspect Feishu documents through the Lark Open Platform Docx API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/feishuDocument/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://open.larksuite.com
- **Vendor API docs:** https://open.larksuite.com/document/server-docs/docs/docs/docx-v1/document/create

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Block](actions/get-block.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/feishuDocument/actions/get-block/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "blockId": "string",
    "documentId": "string"
  }
}'
```

## Actions (6)

### Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tenant Access Token](actions/get-tenant-access-token.md) | create | Retrieves a tenant access token from Feishu. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document](actions/create-document.md) | create | Creates a new document in Feishu Docs. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Get Document](actions/get-document.md) | read | Retrieves document details from Feishu Docs. |
| [Get Raw Document Content](actions/get-raw-document-content.md) | read | Retrieves raw text content from a Feishu document. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Get Block](actions/get-block.md) | read | Retrieves a specific block from a Feishu document. |
| [List Document Blocks](actions/list-document-blocks.md) | read | Retrieves all blocks from a Feishu document. |

