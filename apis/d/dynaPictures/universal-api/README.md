# <img src="https://images.mindcloud.co/apps/icons/dyna-pictures_1774629435593.png" alt="DynaPictures logo" width="28" height="28"> DynaPictures: Universal API

Generate and manage dynamic images, templates, and media assets

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dynaPictures/latest
- **Category:** Marketing
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://dynapictures.com
- **Vendor API docs:** https://dynapictures.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Workspaces](actions/list-workspaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dynaPictures/actions/list-workspaces/run" \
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
| [Delete Asset](actions/delete-asset.md) | delete | Deletes an asset from a DynaPictures workspace. |
| [Get Asset](actions/get-asset.md) | read | Retrieves an asset from a DynaPictures workspace by ID. |
| [List Assets](actions/list-assets.md) | read | Retrieves assets from a DynaPictures workspace. |
| [Update Asset](actions/update-asset.md) | update | Updates an asset in a DynaPictures workspace. |
| [Upload Asset](actions/upload-asset.md) | create | Uploads an asset to a DynaPictures workspace. |

### Generated Image

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Generated Image](actions/delete-generated-image.md) | delete | Deletes a generated image from DynaPictures. |
| [Generate Image](actions/generate-image.md) | create | Creates an image from a DynaPictures template. |
| [Generate Multipage Images](actions/generate-multipage-images.md) | create | Creates images from a multipage DynaPictures template. |

### Generated Pdf

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Multipage PDF](actions/generate-multipage-pdf.md) | create | Creates a PDF from a multipage DynaPictures template. |
| [Generate Template PDF](actions/generate-template-pdf.md) | create | Creates a PDF from a DynaPictures template. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template](actions/get-template.md) | read | Retrieves a template from DynaPictures by UID. |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from DynaPictures. |

### Webhook Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Subscribe Webhook](actions/subscribe-webhook.md) | create | Creates a webhook subscription in DynaPictures. |
| [Unsubscribe Webhook](actions/unsubscribe-webhook.md) | delete | Deletes a webhook subscription from DynaPictures. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workspace](actions/create-workspace.md) | create | Creates a workspace in DynaPictures. |
| [Delete Workspace](actions/delete-workspace.md) | delete | Deletes an existing workspace from DynaPictures. |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves workspaces from DynaPictures. |
| [Update Workspace](actions/update-workspace.md) | update | Updates an existing workspace in DynaPictures. |

