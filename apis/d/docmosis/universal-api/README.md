# <img src="https://images.mindcloud.co/apps/icons/docmosis_1774454445811.png" alt="Docmosis logo" width="28" height="28"> Docmosis: Universal API

Generate documents and manage Docmosis templates

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/docmosis/latest
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.docmosis.com/document-generation-software/cloud/
- **Vendor API docs:** https://apidocs.docmosis.com/cloud/dws4/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Environment Summary](actions/get-environment-summary.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docmosis/actions/get-environment-summary/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Convert File](actions/convert-file.md) | create |  |
| [Render Documents](actions/render-documents.md) | create |  |

### Environment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Environment Ready Status](actions/get-environment-ready-status.md) | read |  |
| [Get Environment Summary](actions/get-environment-summary.md) | read |  |
| [Ping](actions/ping.md) | read |  |

### Image

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Image](actions/delete-image.md) | delete |  |
| [Get Image](actions/get-image.md) | read |  |
| [List Images](actions/list-images.md) | read |  |
| [Upload Image](actions/upload-image.md) | create |  |

### Render Queue

| Action | Operation | Description |
| --- | --- | --- |
| [Get Render Queue](actions/get-render-queue.md) | read |  |

### Render Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Get Render Tags](actions/get-render-tags.md) | read |  |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Template](actions/delete-template.md) | delete |  |
| [Get Template](actions/get-template.md) | read |  |
| [Get Template Details](actions/get-template-details.md) | read |  |
| [Get Template Sample Data](actions/get-template-sample-data.md) | read |  |
| [Get Template Structure](actions/get-template-structure.md) | read |  |
| [List Templates](actions/list-templates.md) | read |  |
| [Upload Template](actions/upload-template.md) | create |  |

### Template Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Upload Template Batch](actions/cancel-upload-template-batch.md) | delete |  |
| [Get Upload Template Batch Status](actions/get-upload-template-batch-status.md) | read |  |
| [Upload Template Batch](actions/upload-template-batch.md) | create |  |

