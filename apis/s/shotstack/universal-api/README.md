# <img src="https://images.mindcloud.co/apps/icons/images-1_1775827543285.png" alt="Shotstack logo" width="28" height="28"> Shotstack: Universal API

Render videos, manage templates, and handle media assets with Shotstack

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/shotstack/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://shotstack.io
- **Vendor API docs:** https://shotstack.io/docs/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Templates](actions/list-templates.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shotstack/actions/list-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (18)

### Asset

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Asset](actions/delete-asset.md) | delete |  |
| [Get Asset](actions/get-asset.md) | read |  |
| [Get Asset by Render ID](actions/get-asset-by-render-id.md) | read |  |
| [Transfer Asset](actions/transfer-asset.md) | create |  |

### Media

| Action | Operation | Description |
| --- | --- | --- |
| [Inspect Media](actions/inspect-media.md) | read |  |

### Render Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Render Status](actions/get-render-status.md) | read |  |
| [Render Asset](actions/render-asset.md) | create |  |

### Source

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Source](actions/delete-source.md) | delete |  |
| [Fetch Source](actions/fetch-source.md) | create |  |
| [Get Source](actions/get-source.md) | read |  |
| [List Sources](actions/list-sources.md) | read |  |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create |  |
| [Delete Template](actions/delete-template.md) | delete |  |
| [List Templates](actions/list-templates.md) | read |  |
| [Render Template](actions/render-template.md) | create |  |
| [Retrieve Template](actions/retrieve-template.md) | read |  |
| [Update Template](actions/update-template.md) | update |  |

### Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Direct Upload](actions/direct-upload.md) | create |  |

