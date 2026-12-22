# <img src="https://images.mindcloud.co/apps/icons/moorcheh-icon_1778169246402.png" alt="Moorcheh logo" width="28" height="28"> Moorcheh: Universal API

Moorcheh provides REST APIs for namespaces, semantic search, text/vector data ingestion, document retrieval, file upload URLs, deletion, and AI answer generation.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/moorcheh/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://moorcheh.ai
- **Vendor API docs:** https://docs.moorcheh.ai/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Namespaces](actions/list-namespaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moorcheh/actions/list-namespaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Answer

| Action | Operation | Description |
| --- | --- | --- |
| [Generate AI Answer](actions/generate-ai-answer.md) | create | Generates an AI answer in Moorcheh from your data. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Documents](actions/delete-documents.md) | delete | Deletes documents from a Moorcheh namespace by ID. |
| [Get Documents](actions/get-documents.md) | read | Retrieves specific documents from a Moorcheh namespace by ID. |
| [Upload Text Data](actions/upload-text-data.md) | create | Uploads text documents to a Moorcheh namespace. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Delete File](actions/delete-file.md) | delete | Deletes files from a Moorcheh namespace in storage. |

### Namespace

| Action | Operation | Description |
| --- | --- | --- |
| [Create Namespace](actions/create-namespace.md) | create | Creates a new namespace in Moorcheh. |
| [Delete Namespace](actions/delete-namespace.md) | delete | Deletes a namespace and its data from Moorcheh. |
| [List Namespaces](actions/list-namespaces.md) | read | Retrieves all namespaces in your Moorcheh account. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search](actions/search.md) | read | Finds relevant results in Moorcheh across selected namespaces. |

### Text Chunk

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Text Data](actions/fetch-text-data.md) | read | Retrieves text chunks from a Moorcheh namespace with cursor pagination. |

### Upload Url

| Action | Operation | Description |
| --- | --- | --- |
| [Get Upload File URL](actions/get-upload-file-url.md) | create | Generates a pre-signed file upload URL in Moorcheh. |

### Vector

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Vectors](actions/delete-vectors.md) | delete | Deletes vectors from a Moorcheh namespace by ID. |
| [Upload Vector Data](actions/upload-vector-data.md) | create | Uploads vector data to a Moorcheh namespace. |

