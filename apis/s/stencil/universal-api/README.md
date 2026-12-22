# <img src="https://images.mindcloud.co/apps/icons/stencil_1774887155385.png" alt="Stencil logo" width="28" height="28"> Stencil: Universal API

Generate, search, and manage images, PDFs, and templates

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/stencil/latest
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://usestencil.com
- **Vendor API docs:** https://docs.usestencil.com/api/authentication

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stencil/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (17)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read |  |

### Airtable Generation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Airtable Image Generation Status](actions/get-airtable-image-generation-status.md) | read |  |
| [Trigger Airtable Image Generation](actions/trigger-airtable-image-generation.md) | update |  |

### Collection

| Action | Operation | Description |
| --- | --- | --- |
| [Create Collection Images](actions/create-collection-images.md) | create |  |
| [Retrieve Collection Images](actions/retrieve-collection-images.md) | read |  |

### Image

| Action | Operation | Description |
| --- | --- | --- |
| [Create Image](actions/create-image.md) | create |  |
| [Create Image Synchronously](actions/create-image-synchronously.md) | create |  |
| [Search Images](actions/search-images.md) | read |  |

### Pdf

| Action | Operation | Description |
| --- | --- | --- |
| [Create PDF](actions/create-pdf.md) | create |  |
| [Get PDF](actions/get-pdf.md) | read |  |
| [Search PDFs](actions/search-pdfs.md) | read |  |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read |  |
| [List Projects](actions/list-projects.md) | read |  |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create Editor Session](actions/create-editor-session.md) | create |  |
| [Get Editor Session](actions/get-editor-session.md) | read |  |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template](actions/get-template.md) | read |  |
| [List Templates](actions/list-templates.md) | read |  |

