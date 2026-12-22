# <img src="https://images.mindcloud.co/apps/icons/langbase_1776191584524.png" alt="Langbase logo" width="28" height="28"> Langbase: Universal API

Build, run, and trace AI pipes, memory, threads, and tools

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/langbase/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://langbase.com
- **Vendor API docs:** https://langbase.com/docs/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Models](actions/list-models.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/langbase/actions/list-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (31)

### Agent Run

| Action | Operation | Description |
| --- | --- | --- |
| [Run Agent](actions/run-agent.md) | create |  |

### Chunking Result

| Action | Operation | Description |
| --- | --- | --- |
| [Chunk Content](actions/chunk-content.md) | create |  |

### Crawl Result

| Action | Operation | Description |
| --- | --- | --- |
| [Crawl Web Pages](actions/crawl-web-pages.md) | read |  |

### Embedding Result

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Embeddings](actions/generate-embeddings.md) | create |  |

### Image Generation

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Images](actions/generate-images.md) | create |  |

### Memory

| Action | Operation | Description |
| --- | --- | --- |
| [Create Memory](actions/create-memory.md) | create |  |
| [Delete Memory](actions/delete-memory.md) | delete |  |
| [List Memories](actions/list-memories.md) | read |  |

### Memory Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create Memory Document Upload URL](actions/create-memory-document-upload-url.md) | create |  |
| [Delete Memory Document](actions/delete-memory-document.md) | delete |  |
| [List Memory Documents](actions/list-memory-documents.md) | read |  |
| [Retry Memory Document Embeddings](actions/retry-memory-document-embeddings.md) | update |  |

### Memory Retrieval

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Memory Chunks](actions/retrieve-memory-chunks.md) | read |  |

### Model

| Action | Operation | Description |
| --- | --- | --- |
| [List Models](actions/list-models.md) | read |  |

### Parsed Document

| Action | Operation | Description |
| --- | --- | --- |
| [Parse Document](actions/parse-document.md) | create |  |

### Pipe

| Action | Operation | Description |
| --- | --- | --- |
| [Create Pipe](actions/create-pipe.md) | create |  |
| [Get Pipe](actions/get-pipe.md) | read |  |
| [List Pipes](actions/list-pipes.md) | read |  |
| [Run Pipe](actions/run-pipe.md) | create |  |
| [Update Pipe](actions/update-pipe.md) | update |  |

### Thread

| Action | Operation | Description |
| --- | --- | --- |
| [Create Thread](actions/create-thread.md) | create |  |
| [Delete Thread](actions/delete-thread.md) | delete |  |
| [Get Thread](actions/get-thread.md) | read |  |
| [Update Thread](actions/update-thread.md) | update |  |

### Thread Message

| Action | Operation | Description |
| --- | --- | --- |
| [Create Thread Messages](actions/create-thread-messages.md) | create |  |
| [Delete Thread Message](actions/delete-thread-message.md) | delete |  |
| [List Thread Messages](actions/list-thread-messages.md) | read |  |
| [Update Thread Message](actions/update-thread-message.md) | update |  |

### Trace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Trace](actions/get-trace.md) | read |  |
| [List Traces](actions/list-traces.md) | read |  |

### Web Search

| Action | Operation | Description |
| --- | --- | --- |
| [Search Web](actions/search-web.md) | read |  |

