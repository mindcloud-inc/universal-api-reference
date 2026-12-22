# <img src="https://images.mindcloud.co/apps/icons/agentset_1776177058844.png" alt="Agentset logo" width="28" height="28"> Agentset: Universal API

Agentset is a RAG-as-a-service platform for namespaces, document ingestion, search, uploads, and hosting configuration management.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/agentset/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://agentset.ai
- **Vendor API docs:** https://docs.agentset.ai/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Namespaces](actions/list-namespaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agentset/actions/list-namespaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Document](actions/delete-document.md) | delete | Deletes a document from Agentset. |
| [Get Document Chunks Download URL](actions/get-document-chunks-download-url.md) | read | Retrieves a presigned download URL for document chunks from Agentset. |
| [Get Document File Download URL](actions/get-document-file-download-url.md) | read | Retrieves a presigned download URL for a source file from Agentset. |
| [List Documents](actions/list-documents.md) | read | Retrieves documents from an Agentset namespace. |
| [Retrieve Document](actions/retrieve-document.md) | read | Retrieves a document from Agentset by ID. |

### Hosting Configuration

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Hosting Configuration](actions/delete-hosting-configuration.md) | delete | Deletes hosting configuration from Agentset. |
| [Enable Hosting](actions/enable-hosting.md) | create | Enables hosting for an Agentset namespace. |
| [Retrieve Hosting Configuration](actions/retrieve-hosting-configuration.md) | read | Retrieves hosting configuration from Agentset. |
| [Update Hosting Configuration](actions/update-hosting-configuration.md) | update | Updates hosting configuration in Agentset. |

### Ingest Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ingest Job](actions/create-ingest-job.md) | create | Creates an ingest job in an Agentset namespace. |
| [Delete Ingest Job](actions/delete-ingest-job.md) | delete | Deletes an ingest job from Agentset. |
| [List Ingest Jobs](actions/list-ingest-jobs.md) | read | Retrieves ingest jobs from an Agentset namespace. |
| [Re-Ingest Job](actions/re-ingest-job.md) | create | Starts re-ingestion for an Agentset ingest job. |
| [Retrieve Ingest Job](actions/retrieve-ingest-job.md) | read | Retrieves an ingest job from Agentset by ID. |

### Namespace

| Action | Operation | Description |
| --- | --- | --- |
| [Create Namespace](actions/create-namespace.md) | create | Creates a new namespace in Agentset. |
| [Delete Namespace](actions/delete-namespace.md) | delete | Deletes a namespace from Agentset. |
| [List Namespaces](actions/list-namespaces.md) | read | Retrieves all namespaces from Agentset. |
| [Retrieve Namespace](actions/retrieve-namespace.md) | read | Retrieves a namespace from Agentset by ID. |
| [Update Namespace](actions/update-namespace.md) | update | Updates an existing namespace in Agentset. |
| [Warm Namespace Cache](actions/warm-namespace-cache.md) | create | Starts a namespace cache warm-up in Agentset. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Namespace](actions/search-namespace.md) | read | Searches an Agentset namespace by query. |

### Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Create Batch Upload URLs](actions/create-batch-upload-urls.md) | create | Creates presigned batch file upload URLs in Agentset. |
| [Create File Upload URL](actions/create-file-upload-url.md) | create | Creates a presigned file upload URL in Agentset. |

