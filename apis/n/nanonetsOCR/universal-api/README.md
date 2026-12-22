# <img src="https://images.mindcloud.co/apps/icons/id4m-fvwy15-logos_1773857838916.png" alt="Nanonets OCR logo" width="28" height="28"> Nanonets OCR: Universal API

Extract document data and automate OCR workflows with Nanonets

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/nanonetsOCR/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://nanonets.com
- **Vendor API docs:** https://apidocs.nanonets.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Available Workflow Types](actions/list-available-workflow-types.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nanonetsOCR/actions/list-available-workflow-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (12)

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Document](actions/delete-document.md) | delete |  |
| [Get Document Data](actions/get-document-data.md) | read |  |
| [List Documents](actions/list-documents.md) | read |  |
| [Upload Document For Processing](actions/upload-document-for-processing.md) | create |  |

### Page

| Action | Operation | Description |
| --- | --- | --- |
| [Get Page Data](actions/get-page-data.md) | read |  |

### Workflow

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workflow](actions/create-workflow.md) | create |  |
| [Get Workflow](actions/get-workflow.md) | read |  |
| [List Workflows](actions/list-workflows.md) | read |  |
| [Set Fields And Table Headers](actions/set-fields-and-table-headers.md) | update |  |

### Workflow Field

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Field Or Table Header](actions/delete-field-or-table-header.md) | delete |  |
| [Update Field Or Table Header](actions/update-field-or-table-header.md) | update |  |

### Workflow Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Available Workflow Types](actions/list-available-workflow-types.md) | read |  |

