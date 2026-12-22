# <img src="https://images.mindcloud.co/apps/icons/634d09b45cb8ac2828065962-modelry-logo_1776278919173.png" alt="Modelry logo" width="28" height="28"> Modelry: Universal API

Manage product assets, modeling requests, and embeds

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/modelry/latest
- **Category:** Commerce
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.modelry.ai
- **Vendor API docs:** https://files.cgtarsenal.com/api/doc/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Workspaces](actions/list-workspaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/modelry/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (18)

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product Asset](actions/create-product-asset.md) | create |  |
| [Delete Product Asset](actions/delete-product-asset.md) | delete |  |
| [Download Product Assets](actions/download-product-assets.md) | read |  |

### Embed

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product Embed](actions/create-product-embed.md) | create |  |
| [Delete Product Embed](actions/delete-product-embed.md) | delete |  |
| [Get Product Embed](actions/get-product-embed.md) | read |  |
| [List Product Embeds](actions/list-product-embeds.md) | read |  |
| [Publish Product Embed](actions/publish-product-embed.md) | update |  |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Create Blob](actions/create-blob.md) | create |  |
| [Upload File](actions/upload-file.md) | create |  |

### Modeling Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create Modeling Request](actions/create-modeling-request.md) | create |  |
| [List Modeling Requests](actions/list-modeling-requests.md) | read |  |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create |  |
| [Delete Product](actions/delete-product.md) | delete |  |
| [Get Product](actions/get-product.md) | read |  |
| [List Products](actions/list-products.md) | read |  |
| [Update Product](actions/update-product.md) | update |  |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspaces](actions/list-workspaces.md) | read |  |

