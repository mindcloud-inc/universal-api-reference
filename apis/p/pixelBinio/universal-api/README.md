# <img src="https://images.mindcloud.co/apps/icons/pixel-binio_1775669005238.png" alt="PixelBin.io logo" width="28" height="28"> PixelBin.io: Universal API

PixelBin.io is a media storage and transformation platform for uploading, organizing, searching, transforming, and delivering assets through its platform APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pixelBinio/latest
- **Category:** Content & Files / Storage
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.pixelbin.io
- **Vendor API docs:** https://www.pixelbin.io/docs/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Files](actions/list-files.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pixelBinio/actions/list-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Application

| Action | Operation | Description |
| --- | --- | --- |
| [Get App Org Details](actions/get-app-org-details.md) | read | Retrieves app and organization details from PixelBin.io. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Delete File](actions/delete-file.md) | delete | Deletes an existing file from PixelBin.io. |
| [Delete Files](actions/delete-files.md) | delete | Deletes multiple files from PixelBin.io storage. |
| [Upload File](actions/file-upload.md) | create | Creates a new uploaded file in PixelBin.io. |
| [Get File By File ID](actions/get-file-by-file-id.md) | read | Retrieves a file from PixelBin.io by file ID. |
| [Get File By ID](actions/get-file-by-id.md) | read | Retrieves a file from PixelBin.io by internal ID. |
| [List Files](actions/list-files.md) | read | Retrieves files and folders from PixelBin.io storage. |
| [Update File](actions/update-file.md) | update | Updates an existing file in PixelBin.io. |
| [Upload Asset From URL](actions/url-upload.md) | create | Creates a new uploaded file in PixelBin.io from a URL. |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create | Creates a new folder in PixelBin.io. |
| [Delete Folder](actions/delete-folder.md) | delete | Deletes an existing folder from PixelBin.io. |
| [Get Folder Ancestors](actions/get-folder-ancestors.md) | read | Retrieves folder ancestors from PixelBin.io storage. |
| [Get Folder Details](actions/get-folder-details.md) | read | Retrieves folder details from PixelBin.io storage. |
| [Update Folder](actions/update-folder.md) | update | Updates an existing folder in PixelBin.io. |

### Playground Asset

| Action | Operation | Description |
| --- | --- | --- |
| [Get Default Asset For Playground](actions/get-default-asset-for-playground.md) | read | Retrieves the default playground asset from PixelBin.io. |

### Preset

| Action | Operation | Description |
| --- | --- | --- |
| [Add Preset](actions/add-preset.md) | create | Creates a new preset in PixelBin.io. |
| [Delete Preset](actions/delete-preset.md) | delete | Deletes an existing preset from PixelBin.io. |
| [Get Preset](actions/get-preset.md) | read | Retrieves a preset from PixelBin.io by name. |
| [List Presets](actions/list-presets.md) | read | Retrieves preset records from your PixelBin.io account. |
| [Update Preset](actions/update-preset.md) | update | Updates an existing preset in PixelBin.io. |

### Signed Multipart Upload Url

| Action | Operation | Description |
| --- | --- | --- |
| [Create Signed URL V2](actions/create-signed-url-v2.md) | create | Creates a new signed multipart upload URL in PixelBin.io. |

### Signed Upload Url

| Action | Operation | Description |
| --- | --- | --- |
| [Create Signed URL](actions/create-signed-url.md) | create | Creates a new signed upload URL in PixelBin.io. |

### Subscription Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subscription Usage](actions/get-subscription-usage.md) | read | Retrieves subscription usage details from PixelBin.io. |

### Transformation Context

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transformation Context](actions/get-transformation-context.md) | read | Retrieves transformation context from a PixelBin.io URL. |

### Transformation Module

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transformation Module](actions/get-transformation-module.md) | read | Retrieves a transformation module from PixelBin.io playground. |
| [List Transformation Modules](actions/list-transformation-modules.md) | read | Retrieves transformation modules from the PixelBin.io playground. |

### Transformation Module Credentials

| Action | Operation | Description |
| --- | --- | --- |
| [Add Transformation Module Credentials](actions/add-credentials.md) | create | Creates new transformation module credentials in PixelBin.io. |
| [Delete Transformation Module Credentials](actions/delete-credentials.md) | delete | Deletes transformation module credentials from PixelBin.io. |
| [Update Transformation Module Credentials](actions/update-credentials.md) | update | Updates transformation module credentials in PixelBin.io. |

### Usage Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Usage](actions/get-current-usage.md) | read | Retrieves current usage details from PixelBin.io. |

