# <img src="https://images.mindcloud.co/apps/icons/activemerge_1775072919335.png" alt="ActiveMerge logo" width="28" height="28"> ActiveMerge: Universal API

ActiveMerge API for generating and merging documents/images from templates, listing templates/workflows/files, and retrieving generated outputs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/activeMerge/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://activemerge.com
- **Vendor API docs:** https://app.activemerge.com/api/documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Credits](actions/get-user-credits.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/activeMerge/actions/get-user-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Document](actions/generate-document.md) | create | Generates a document from a template in ActiveMerge. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [List Files](actions/list-files.md) | read | Retrieves files and folders for the authenticated user from ActiveMerge. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [List Image Templates](actions/list-image-templates.md) | read | Retrieves image templates for the authenticated user from ActiveMerge. |
| [List Templates](actions/list-templates.md) | read | Retrieves templates for the authenticated user from ActiveMerge. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Credits](actions/get-user-credits.md) | read | Retrieves remaining user credits from ActiveMerge. |

### Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Workflow Documents](actions/generate-workflow-documents.md) | create | Generates documents from a workflow in ActiveMerge. |
| [List Workflows](actions/list-workflows.md) | read | Retrieves workflows for the authenticated user from ActiveMerge. |

