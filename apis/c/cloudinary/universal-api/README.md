# <img src="https://images.mindcloud.co/apps/icons/cloudinary_1773333349234.png" alt="Cloudinary logo" width="28" height="28"> Cloudinary: Universal API

Upload, manage, search, and transform media assets

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cloudinary/latest
- **Category:** Content & Files / Storage
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://cloudinary.com
- **Vendor API docs:** https://cloudinary.com/documentation/cloudinary_references

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Ping](actions/ping.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudinary/actions/ping/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (26)

### Asset

| Action | Operation | Description |
| --- | --- | --- |
| [Apply Explicit Asset Actions](actions/apply-explicit-asset-actions.md) | update | Applies explicit asset actions in Cloudinary. |
| [Delete Asset](actions/delete-asset.md) | delete | Deletes an asset from your Cloudinary account. |
| [Rename Asset](actions/rename-asset.md) | update | Renames an asset in your Cloudinary account. |
| [Upload Asset](actions/upload-asset.md) | create | Uploads an asset to your Cloudinary account. |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create | Creates a folder in your Cloudinary account. |
| [Delete Folder](actions/delete-folder.md) | delete | Deletes a folder from your Cloudinary account. |
| [List Folders](actions/list-folders.md) | read | Retrieves folders from your Cloudinary account. |
| [List Subfolders](actions/list-subfolders.md) | read | Retrieves subfolders from a Cloudinary folder. |
| [Search Folders](actions/search-folders.md) | read | Finds folders in Cloudinary by search expression. |

### Ping

| Action | Operation | Description |
| --- | --- | --- |
| [Ping](actions/ping.md) | read | Pings the Cloudinary Admin API connection. |

### Resource

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Resources by Asset IDs](actions/delete-resources-by-asset-ids.md) | delete | Deletes Cloudinary resources by asset IDs. |
| [Delete Resources by Public IDs](actions/delete-resources-by-public-ids.md) | delete | Deletes Cloudinary resources by public IDs. |
| [Get Resource by Asset ID](actions/get-resource-by-asset-id.md) | read | Retrieves a Cloudinary resource by asset ID. |
| [Get Resource by Public ID](actions/get-resource-by-public-id.md) | read | Retrieves a Cloudinary resource by public ID. |
| [List Resources](actions/list-resources.md) | read | Retrieves resources from your Cloudinary account. |
| [List Resources by Asset Folder](actions/list-resources-by-asset-folder.md) | read | Retrieves resources from a specific Cloudinary asset folder. |
| [List Resources by Tag](actions/list-resources-by-tag.md) | read | Retrieves Cloudinary resources by tag value. |
| [Search Resources](actions/search-resources.md) | read | Finds resources in Cloudinary by search expression. |
| [Update Resource Details](actions/update-resource-details.md) | update | Updates resource details in your Cloudinary account. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from your Cloudinary account. |

### Upload Preset

| Action | Operation | Description |
| --- | --- | --- |
| [Create Upload Preset](actions/create-upload-preset.md) | create | Creates an upload preset in Cloudinary. |
| [Delete Upload Preset](actions/delete-upload-preset.md) | delete | Deletes an upload preset from Cloudinary. |
| [Get Upload Preset](actions/get-upload-preset.md) | read | Retrieves an upload preset from Cloudinary. |
| [List Upload Presets](actions/list-upload-presets.md) | read | Retrieves upload presets from your Cloudinary account. |
| [Update Upload Preset](actions/update-upload-preset.md) | update | Updates an upload preset in Cloudinary. |

### Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Usage](actions/get-usage.md) | read | Retrieves account usage details from Cloudinary. |

