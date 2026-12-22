# <img src="https://images.mindcloud.co/apps/icons/flackon-logo_1773686465359.jpeg" alt="Docupilot logo" width="28" height="28"> Docupilot: Universal API

Generate documents, manage templates, deliveries, content blocks, and e-signature envelopes in Docupilot.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/docupilot/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.docupilot.app/
- **Vendor API docs:** https://help.docupilot.app/developers/api-overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Folders](actions/list-folders.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docupilot/actions/list-folders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Document](actions/generate-document.md) | create | Generates a document from a Docupilot template. |
| [List Generated Documents](actions/list-generated-documents.md) | read | Retrieves generated document history from Docupilot. |
| [Retry Document Delivery](actions/retry-document-delivery.md) | create | Retries failed document delivery in Docupilot. |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create | Creates a folder in Docupilot. |
| [Delete Folder](actions/delete-folder.md) | delete | Deletes an existing folder from Docupilot. |
| [List Folders](actions/list-folders.md) | read | Retrieves folders from Docupilot. |
| [Update Folder](actions/update-folder.md) | update | Updates an existing folder in Docupilot. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Copy Template](actions/copy-template.md) | create | Copies a template in Docupilot. |
| [Create Template](actions/create-template.md) | create | Creates a template in Docupilot. |
| [Create Template Delivery](actions/create-template-delivery.md) | create | Creates a template delivery in Docupilot. |
| [Create Template Merge Link](actions/create-template-merge-link.md) | create | Creates a template merge link in Docupilot. |
| [Delete Template](actions/delete-template.md) | delete | Moves a template to trash in Docupilot. |
| [Delete Template Delivery](actions/delete-template-delivery.md) | delete | Deletes a template delivery from Docupilot. |
| [Delete Template Merge Link](actions/delete-template-merge-link.md) | delete | Deletes a template merge link from Docupilot. |
| [Delete Template Permanently](actions/delete-template-permanently.md) | delete | Permanently deletes a trashed template from Docupilot. |
| [Get Content Block](actions/get-content-block.md) | read | Retrieves a content block from Docupilot. |
| [Get Template](actions/get-template.md) | read | Retrieves a template from Docupilot. |
| [Get Template Delivery](actions/get-template-delivery.md) | read | Retrieves a template delivery from Docupilot. |
| [Get Template Schema](actions/get-template-schema.md) | read | Retrieves a template schema from Docupilot. |
| [Get Template Test Data](actions/get-template-test-data.md) | read | Retrieves template test data from Docupilot. |
| [List Content Blocks](actions/list-content-blocks.md) | read | Retrieves content blocks from Docupilot. |
| [List Template Deliveries](actions/list-template-deliveries.md) | read | Retrieves template deliveries from Docupilot. |
| [List Template Merge Links](actions/list-template-merge-links.md) | read | Retrieves template merge links from Docupilot. |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from Docupilot. |
| [List Trashed Templates](actions/list-trashed-templates.md) | read | Retrieves trashed templates from Docupilot. |
| [Restore Template From Trash](actions/restore-template-from-trash.md) | update | Restores a template from trash in Docupilot. |
| [Update Template](actions/update-template.md) | update | Updates an existing template in Docupilot. |
| [Update Template Content](actions/update-template-content.md) | update | Updates template content in Docupilot. |
| [Update Template Delivery](actions/update-template-delivery.md) | update | Updates an existing template delivery in Docupilot. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Workspace](actions/get-current-workspace.md) | read | Retrieves current workspace details from Docupilot. |

