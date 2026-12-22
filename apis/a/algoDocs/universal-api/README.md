# <img src="https://images.mindcloud.co/apps/icons/idvq-cci-naf-logos_1774893528732.png" alt="AlgoDocs logo" width="28" height="28"> AlgoDocs: Universal API

Automate document extraction, classification, and review workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/algoDocs/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://algodocs.com
- **Vendor API docs:** https://api.algodocs.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/algoDocs/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (8)

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Document From Local Path](actions/upload-document-from-local-path.md) | create | Creates a document in AlgoDocs from a local file. |
| [Upload Document From URL](actions/upload-document-from-url.md) | create | Creates a document in AlgoDocs from a public URL. |
| [Upload Document With Base64](actions/upload-document-with-base64.md) | create | Creates a document in AlgoDocs from base64 content. |

### Extracted Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Extracted Data of a Single Document](actions/get-extracted-data-of-a-single-document.md) | read | Retrieves extracted data from one AlgoDocs document. |
| [Get Extracted Data of Multiple Documents](actions/get-extracted-data-of-multiple-documents.md) | read | Retrieves extracted data from AlgoDocs documents by extractor. |

### Extractor

| Action | Operation | Description |
| --- | --- | --- |
| [List Document Data Extractors](actions/list-document-data-extractors.md) | read | Retrieves document data extractors from AlgoDocs. |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [List Folders](actions/list-folders.md) | read | Retrieves folders from your AlgoDocs account. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current AlgoDocs user. |

