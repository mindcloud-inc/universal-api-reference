# <img src="https://images.mindcloud.co/apps/icons/morphik-icon_1776455846372.png" alt="DataBridge logo" width="28" height="28"> DataBridge: Universal API

Morphik is a document intelligence and retrieval platform for ingesting files and text, managing documents and folders, querying knowledge bases, managing chats, models, API keys, and cloud apps, and using enterprise connectors.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dataBridge/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 71
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.morphik.ai/
- **Vendor API docs:** https://www.morphik.ai/docs/api-reference/getting-started

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Available Models](actions/get-available-models.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataBridge/actions/get-available-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (71)

### API Keys

| Action | Operation | Description |
| --- | --- | --- |
| [List Api Keys](actions/list-api-keys.md) | read | Retrieves API keys from DataBridge. |
| [Save API Key](actions/save-api-key.md) | create | Saves a provider API key in DataBridge. |

### Applications

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Cloud App](actions/delete-cloud-app.md) | delete | Deletes a cloud app and its resources from DataBridge. |
| [Generate Cloud Uri](actions/generate-cloud-uri.md) | create | Generates an authenticated cloud app URI in DataBridge. |
| [List Cloud Apps](actions/list-cloud-apps.md) | read | Retrieves cloud apps from DataBridge. |
| [Rename Cloud App](actions/rename-cloud-app.md) | update | Updates a cloud app name in DataBridge. |
| [Rotate App Token](actions/rotate-app-token.md) | create | Rotates a cloud app token in DataBridge. |

### Audit Logs

| Action | Operation | Description |
| --- | --- | --- |
| [Get Logs](actions/get-logs.md) | read | Retrieves audit logs from DataBridge. |

### Connectors

| Action | Operation | Description |
| --- | --- | --- |
| [Connector Oauth Callback](actions/connector-oauth-callback.md) | read | Handles a connector OAuth callback in DataBridge. |
| [Disconnect Connector](actions/disconnect-connector.md) | update | Disconnects a connector and removes its credentials in DataBridge. |
| [Finalize Auth](actions/finalize-auth.md) | update | Finalizes authentication for a connector in DataBridge. |
| [Finalize Manual Auth](actions/finalize-manual-auth.md) | update | Finalizes connector authentication manually in DataBridge. |
| [Get Auth Status For Connector](actions/get-auth-status-for-connector.md) | read | Retrieves connector auth status from DataBridge. |
| [Get Connector Status](actions/get-connector-status.md) | read | Retrieves a connector's authentication status in DataBridge. |
| [Get Initiate Auth Url](actions/get-initiate-auth-url.md) | read | Retrieves a connector auth URL from DataBridge. |
| [Ingest Connector File](actions/ingest-connector-file.md) | create | Ingests a single file from a connector in DataBridge. |
| [Ingest Repository](actions/ingest-repository.md) | create | Ingests an entire GitHub repository into DataBridge. |
| [Initiate Auth](actions/initiate-auth.md) | create | Initiates the OAuth flow for a connector in DataBridge. |
| [List Connector Files](actions/list-connector-files.md) | read | Retrieves files from a connector in DataBridge. |
| [List Files For Connector](actions/list-files-for-connector.md) | read | Retrieves files and folders for a connector in DataBridge. |

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Chat History](actions/get-chat-history.md) | read | Retrieves chat history from DataBridge. |
| [List Chat Conversations](actions/list-chat-conversations.md) | read | Retrieves chat conversations from DataBridge. |
| [Update Chat Title](actions/update-chat-title.md) | update | Updates a chat title in DataBridge. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Get Chunks](actions/batch-get-chunks.md) | read | Retrieves document chunks from DataBridge in batches. |
| [Batch Get Documents](actions/batch-get-documents.md) | read | Retrieves documents from DataBridge in batches. |
| [Batch Ingest Files](actions/batch-ingest-files.md) | create | Creates documents in DataBridge from multiple files. |
| [Delete Document](actions/delete-document.md) | delete | Deletes a document from DataBridge. |
| [Delete Document V2](actions/delete-document-v2.md) | delete |  |
| [Download Document File](actions/download-document-file.md) | read | Downloads a document file from DataBridge. |
| [Extract Document Pages](actions/extract-document-pages.md) | create | Extracts pages from a document in DataBridge. |
| [Get Document](actions/get-document.md) | read | Retrieves a document from DataBridge. |
| [Get Document By Filename](actions/get-document-by-filename.md) | read | Retrieves a document from DataBridge by filename. |
| [Get Document Download URL](actions/get-document-download-url.md) | read | Retrieves a document download URL from DataBridge. |
| [Get Document Status](actions/get-document-status.md) | read | Retrieves a document's status from DataBridge. |
| [Get Document Summary](actions/get-document-summary.md) | read | Retrieves a document summary from DataBridge. |
| [Ingest Document V2](actions/ingest-document-v2.md) | create |  |
| [Ingest File](actions/ingest-file.md) | create | Creates a document in DataBridge from a file. |
| [Ingest Text](actions/ingest-text.md) | create | Creates a document in DataBridge from text. |
| [List Docs](actions/list-docs.md) | read | Retrieves documents from the DataBridge workspace. |
| [List Docs (Legacy Route)](actions/list-docs-legacy-route.md) | read | Retrieves documents from DataBridge using the legacy route. |
| [Requeue Ingest Jobs](actions/requeue-ingest-jobs.md) | update | Requeues document ingest jobs in DataBridge. |
| [Retrieve Chunks](actions/retrieve-chunks.md) | read | Retrieves document chunks from DataBridge. |
| [Retrieve Chunks Grouped](actions/retrieve-chunks-grouped.md) | read | Retrieves grouped document chunks from DataBridge. |
| [Retrieve Chunks V2](actions/retrieve-chunks-v2.md) | read |  |
| [Retrieve Documents](actions/retrieve-documents.md) | read | Retrieves matching documents from DataBridge. |
| [Search Documents By Name](actions/search-documents-by-name.md) | read | Finds documents in DataBridge by filename. |
| [Update Document File](actions/update-document-file.md) | update | Updates a document file in DataBridge. |
| [Update Document Metadata](actions/update-document-metadata.md) | update | Updates document metadata in DataBridge. |
| [Update Document Text](actions/update-document-text.md) | update | Updates a document's text in DataBridge. |
| [Upsert Document Summary](actions/upsert-document-summary.md) | update | Creates or updates a document summary in DataBridge. |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [Add Document To Folder](actions/add-document-to-folder.md) | create | Adds a document to a folder in DataBridge. |
| [Create Folder](actions/create-folder.md) | create | Creates a folder in DataBridge. |
| [Delete Folder](actions/delete-folder.md) | delete | Deletes a folder from DataBridge. |
| [Folder Details](actions/folder-details.md) | create | Retrieves folder details from DataBridge. |
| [Get Folder](actions/get-folder.md) | read | Retrieves a folder from DataBridge. |
| [Get Folder Summary](actions/get-folder-summary.md) | read | Retrieves a folder summary from DataBridge. |
| [List Folder Summaries](actions/list-folder-summaries.md) | read | Retrieves folder summaries from DataBridge. |
| [List Folders](actions/list-folders.md) | read | Retrieves folders from the DataBridge workspace. |
| [Move Folder](actions/move-folder.md) | update |  |
| [Remove Document From Folder](actions/remove-document-from-folder.md) | delete | Removes a document from a folder in DataBridge. |
| [Upsert Folder Summary](actions/upsert-folder-summary.md) | update | Creates or updates a folder summary in DataBridge. |

### Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Get App Storage Usage](actions/get-app-storage-usage.md) | read | Retrieves app storage usage from DataBridge. |

### Models

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Model](actions/delete-model.md) | delete | Deletes a model from DataBridge. |
| [Get Available Models](actions/get-available-models.md) | read | Retrieves available models from DataBridge. |
| [Get Available Models For Selection](actions/get-available-models-for-selection.md) | read | Retrieves available models for selection in DataBridge. |
| [List Custom Models](actions/list-custom-models.md) | read | Retrieves custom models from DataBridge. |
| [Save Model](actions/save-model.md) | create | Saves a custom model configuration in DataBridge. |

### Queries

| Action | Operation | Description |
| --- | --- | --- |
| [Query Completion](actions/query-completion.md) | read | Generates a completion in DataBridge using relevant chunks. |
| [Query Document](actions/query-document.md) | read | Runs a one-off document analysis in DataBridge. |

### Services

| Action | Operation | Description |
| --- | --- | --- |
| [Health Check](actions/health-check.md) | read | Checks overall DataBridge service health. |
| [Ping Health](actions/ping-health.md) | read | Checks the DataBridge ping endpoint. |

