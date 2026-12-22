# <img src="https://images.mindcloud.co/apps/icons/m-sshare-point_1776192578963.png" alt="MS SharePoint logo" width="28" height="28"> MS SharePoint: Universal API

Connect to SharePoint sites, lists, drives, files, and permissions through Microsoft Graph.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mSSharePoint/latest
- **Category:** Content & Files / Storage
- **Actions:** 27
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.microsoft.com/microsoft-365/sharepoint/collaboration
- **Vendor API docs:** https://learn.microsoft.com/en-us/graph/sharepoint-concept-overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Root Site](actions/get-root-site.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mSSharePoint/actions/get-root-site/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (27)

### Columns

| Action | Operation | Description |
| --- | --- | --- |
| [List List Columns](actions/list-list-columns.md) | read | Retrieves columns from a SharePoint list. |

### Drive Items

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Drive Item](actions/delete-drive-item.md) | delete | Deletes a SharePoint drive item. |
| [Get Drive Item](actions/get-drive-item.md) | read | Retrieves a SharePoint drive item. |
| [Get Drive Item By Path](actions/get-drive-item-by-path.md) | read | Retrieves a SharePoint drive item using it's path relative to the root folder. |
| [List Drive Root Items](actions/list-drive-root-items.md) | read | Retrieves items from a SharePoint drive root folder. |
| [List Folder Items](actions/list-folder-items.md) | read | Retrieves items from a SharePoint folder. |
| [Search Drive Items](actions/search-drive-items.md) | read | Finds drive items in SharePoint by search term. |

### Drives

| Action | Operation | Description |
| --- | --- | --- |
| [Get Drive](actions/get-drive.md) | read | Retrieves a SharePoint drive. |
| [List Site Drives](actions/list-site-drives.md) | read | Retrieves drives for a SharePoint site. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Download File](actions/download-file.md) | read | Downloads a file from SharePoint. |
| [Upload File](actions/upload-file.md) | create | Uploads a file to SharePoint. |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create | Creates a new folder in SharePoint. |

### List Item Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Get List Item Fields](actions/get-list-item-fields.md) | read | Retrieves field values for a SharePoint list item. |

### List Items

| Action | Operation | Description |
| --- | --- | --- |
| [Create List Item](actions/create-list-item.md) | create | Creates a new item in a SharePoint list. |
| [Delete List Item](actions/delete-list-item.md) | delete | Deletes an item from a SharePoint list. |
| [Get List Item](actions/get-list-item.md) | read | Retrieves a SharePoint list item. |
| [List List Items](actions/list-list-items.md) | read | Retrieves items from a SharePoint list. |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Get List](actions/get-list.md) | read | Retrieves a SharePoint list. |
| [List Site Lists](actions/list-site-lists.md) | read | Retrieves lists for a SharePoint site. |

### Permissions

| Action | Operation | Description |
| --- | --- | --- |
| [List Drive Item Permissions](actions/list-drive-item-permissions.md) | read | Retrieves permissions for a SharePoint drive item. |

### Sites

| Action | Operation | Description |
| --- | --- | --- |
| [Get Root Site](actions/get-root-site.md) | read | Retrieves the root SharePoint site. |
| [Get Site](actions/get-site.md) | read | Retrieves a SharePoint site. |
| [Get Site By Path](actions/get-site-by-path.md) | read | Retrieves a SharePoint site by path. |
| [List Subsites](actions/list-subsites.md) | read | Retrieves subsites for a SharePoint site. |
| [Search Sites](actions/search-sites.md) | read | Finds SharePoint sites by search term. |

### Upload Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create Upload Session](actions/create-upload-session.md) | create |  |
| [Upload Bytes to Upload Session](actions/upload-bytes-to-upload-session.md) | update |  |

