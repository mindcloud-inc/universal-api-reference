# <img src="https://images.mindcloud.co/apps/icons/screenshot-2026-03-31-140842_1774976952225.png" alt="Docubee logo" width="28" height="28"> Docubee: Universal API

Docubee is a document workflow and eSignature platform for managing documents, workflow templates, workflow instances, signature processes, embedded experiences, and short URL generation.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/docubee/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.docubee.com
- **Vendor API docs:** https://docs.docubee.app/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Documents](actions/list-documents.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docubee/actions/list-documents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (28)

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Document](actions/delete-document.md) | delete | Deletes an existing document from Docubee. |
| [Download Document](actions/download-document.md) | read | Downloads a document from Docubee. |
| [List Documents](actions/list-documents.md) | read | Retrieves documents from Docubee. |
| [List Instance Documents](actions/list-instance-documents.md) | read | Retrieves documents for a Docubee workflow instance. |
| [Replace Document Content](actions/replace-document-content.md) | create | Replaces templated content in a Docubee document. |
| [Set Document Fields](actions/set-document-fields.md) | update | Sets fields on a document in Docubee. |
| [Update Document](actions/update-document.md) | update | Updates an existing document in Docubee. |
| [Upload Document](actions/upload-document.md) | create | Uploads a new document to Docubee. |

### Embed Session

| Action | Operation | Description |
| --- | --- | --- |
| [Embed Field Placement](actions/embed-field-placement.md) | create | Creates an embedded field placement session in Docubee. |
| [Embed Signing](actions/embed-signing.md) | create | Creates an embedded signing session in Docubee. |
| [Embed Web Form](actions/embed-web-form.md) | create | Creates an embedded web form session in Docubee. |
| [Embed Workflow Runtime](actions/embed-workflow-runtime.md) | create | Creates an embedded workflow runtime session in Docubee. |
| [Embed Workflow Start](actions/embed-workflow-start.md) | create | Creates an embedded workflow start session in Docubee. |

### Short Url

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Short URL](actions/generate-short-url.md) | create | Generates a temporary short URL for a Docubee link. |

### Signature Request

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Signature Process](actions/delete-signature-process.md) | delete | Deletes a signature process from Docubee. |
| [Get Signature Process Status](actions/get-signature-process-status.md) | read | Retrieves the status of a Docubee signature process. |
| [List Signature Processes](actions/list-signature-processes.md) | read | Retrieves signature processes from Docubee. |
| [Start Signature Process](actions/start-signature-process.md) | create | Starts a signature process in Docubee. |

### Workflow Run

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Instance](actions/cancel-instance.md) | delete | Cancels or removes a Docubee workflow instance. |
| [List Instance Properties](actions/list-instance-properties.md) | read | Retrieves properties for a Docubee workflow instance. |
| [List Workflow Instances](actions/list-workflow-instances.md) | read | Retrieves instances for a Docubee workflow. |
| [Start Workflow](actions/start-workflow.md) | create | Starts a workflow in Docubee. |

### Workflow Task

| Action | Operation | Description |
| --- | --- | --- |
| [List Instance Tasks](actions/list-instance-tasks.md) | read | Retrieves tasks for a Docubee workflow instance. |

### Workflow Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workflow](actions/create-workflow.md) | create | Creates a new workflow in Docubee. |
| [Export Workflow](actions/export-workflow.md) | read | Exports a workflow from Docubee. |
| [Get Workflow Start Form Data](actions/get-workflow-start-form-data.md) | read | Retrieves start form fields for a Docubee workflow. |
| [Import Workflow](actions/import-workflow.md) | update | Imports a workflow into Docubee. |
| [List Workflows](actions/list-workflows.md) | read | Retrieves workflows from Docubee. |

