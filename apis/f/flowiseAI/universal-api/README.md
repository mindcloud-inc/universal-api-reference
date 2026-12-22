# <img src="https://images.mindcloud.co/apps/icons/128289781_1776795008941.png" alt="FlowiseAI logo" width="28" height="28"> FlowiseAI: Universal API

FlowiseAI is an open-source visual platform for building and operating LLM apps, agents, chatflows, tools, document stores, and prediction APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/flowiseAI/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://flowiseai.com/
- **Vendor API docs:** https://docs.flowiseai.com/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Chatflows](actions/list-chatflows.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flowiseAI/actions/list-chatflows/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Attachment Array](actions/create-attachment-array.md) | create | Creates an attachment array for a FlowiseAI chat. |

### Chatflow

| Action | Operation | Description |
| --- | --- | --- |
| [Create Chatflow](actions/create-chatflow.md) | create | Creates a new chatflow in FlowiseAI. |
| [Delete Chatflow](actions/delete-chatflow.md) | delete | Deletes an existing chatflow from FlowiseAI. |
| [Get Chatflow](actions/get-chatflow.md) | read | Retrieves a specific chatflow from FlowiseAI. |
| [Get Chatflow by API Key](actions/get-chatflow-by-api-key.md) | read | Retrieves a FlowiseAI chatflow by API key. |
| [List Chatflows](actions/list-chatflows.md) | read | Retrieves a list of chatflows from FlowiseAI. |
| [Update Chatflow](actions/update-chatflow.md) | update | Updates an existing chatflow in FlowiseAI. |

### Document Store

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document Store](actions/create-document-store.md) | create | Creates a new document store in FlowiseAI. |
| [Delete Document Store](actions/delete-document-store.md) | delete | Deletes an existing document store from FlowiseAI. |
| [Get Document Store](actions/get-document-store.md) | read | Retrieves a specific document store from FlowiseAI. |
| [List Document Stores](actions/list-document-stores.md) | read | Retrieves all document stores from FlowiseAI. |
| [Refresh Document Store](actions/refresh-document-store.md) | update | Reprocesses all documents in a FlowiseAI document store. |
| [Update Document Store](actions/update-document-store.md) | update | Updates an existing document store in FlowiseAI. |
| [Upsert Document Store](actions/upsert-document-store.md) | update | Upserts documents in a FlowiseAI document store. |

### Document Store Chunk

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Document Store Chunk](actions/delete-document-store-chunk.md) | delete | Deletes a specific document chunk from FlowiseAI. |
| [List Document Store Chunks](actions/list-document-store-chunks.md) | read | Retrieves chunks from a FlowiseAI document loader. |
| [Update Document Store Chunk](actions/update-document-store-chunk.md) | update | Updates a specific document chunk in FlowiseAI. |

### Document Store Loader

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Document Store Loader](actions/delete-document-store-loader.md) | delete | Deletes a document loader and chunks from FlowiseAI. |

### Document Store Vector Query

| Action | Operation | Description |
| --- | --- | --- |
| [Query Document Store Vector Store](actions/query-document-store-vector-store.md) | read | Queries a FlowiseAI document store vector store. |

### Document Store Vector Store

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Document Store Vector Store](actions/delete-document-store-vector-store.md) | delete | Deletes vector store data from a FlowiseAI document store. |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [Ping Flowise API](actions/ping-flowise-api.md) | read | Checks whether the FlowiseAI server is running. |

### Tool

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tool](actions/create-tool.md) | create | Creates a new tool in FlowiseAI. |
| [Delete Tool](actions/delete-tool.md) | delete | Deletes an existing tool from FlowiseAI. |
| [Get Tool](actions/get-tool.md) | read | Retrieves a specific tool from FlowiseAI. |
| [List Tools](actions/list-tools.md) | read | Retrieves a list of tools from FlowiseAI. |
| [Update Tool](actions/update-tool.md) | update | Updates an existing tool in FlowiseAI. |

### Variable

| Action | Operation | Description |
| --- | --- | --- |
| [Create Variable](actions/create-variable.md) | create | Creates a new variable in FlowiseAI. |
| [Delete Variable](actions/delete-variable.md) | delete | Deletes an existing variable from FlowiseAI. |
| [List Variables](actions/list-variables.md) | read | Retrieves a list of variables from FlowiseAI. |
| [Update Variable](actions/update-variable.md) | update | Updates an existing variable in FlowiseAI. |

