# <img src="https://images.mindcloud.co/apps/icons/erasebg_1775150488463.png" alt="Erase.bg logo" width="28" height="28"> Erase.bg: Universal API

Remove image backgrounds and manage AI media-processing assets with Erase.bg

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/erasebg/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.erase.bg/
- **Vendor API docs:** https://www.erase.bg/g/api/remove-background

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Files](actions/list-files.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/erasebg/actions/list-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (19)

### App Details

| Action | Operation | Description |
| --- | --- | --- |
| [Get App Details](actions/get-app-details.md) | read | Retrieves app details from Erase.bg. |

### Default Asset

| Action | Operation | Description |
| --- | --- | --- |
| [Get Default Asset For Playground](actions/get-default-asset-for-playground.md) | read | Retrieves the default playground asset from Erase.bg. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Delete File](actions/delete-file.md) | delete | Deletes a file from Erase.bg storage. |
| [Get File By File ID](actions/get-file-by-file-id.md) | read | Retrieves a file from Erase.bg by file ID. |
| [Get File By ID](actions/get-file-by-id.md) | read | Retrieves a file from Erase.bg by internal ID. |
| [List Files](actions/list-files.md) | read | Retrieves files from Erase.bg storage by search filters. |
| [Update File](actions/update-file.md) | update | Updates a file in Erase.bg storage. |
| [Upload Asset From URL](actions/upload-asset-from-url.md) | create | Creates a file in Erase.bg from a URL. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Files](actions/delete-files.md) | delete | Deletes multiple files from Erase.bg storage. |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create | Creates a folder in Erase.bg storage. |
| [Delete Folder](actions/delete-folder.md) | delete | Deletes a folder from Erase.bg storage. |
| [Get Folder Details](actions/get-folder-details.md) | read | Retrieves folder details from Erase.bg storage. |
| [Update Folder](actions/update-folder.md) | update | Updates a folder in Erase.bg storage. |

### Folder Ancestors

| Action | Operation | Description |
| --- | --- | --- |
| [Get Folder Ancestors](actions/get-folder-ancestors.md) | read | Retrieves folder ancestors from Erase.bg storage. |

### Signed Multipart Upload Url

| Action | Operation | Description |
| --- | --- | --- |
| [Create Signed Multipart Upload URL](actions/create-signed-multipart-upload-url.md) | create | Creates a signed multipart upload URL in Erase.bg. |

### Signed Upload Url

| Action | Operation | Description |
| --- | --- | --- |
| [Create Signed Upload URL](actions/create-signed-upload-url.md) | create | Creates a signed upload URL in Erase.bg. |

### Transformation Module

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transformation Module](actions/get-transformation-module.md) | read | Retrieves a transformation module from Erase.bg. |

### Transformation Modules

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transformation Modules](actions/get-transformation-modules.md) | read | Retrieves transformation modules from Erase.bg. |

### Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Usage](actions/get-current-usage.md) | read | Retrieves current usage details from Erase.bg. |

