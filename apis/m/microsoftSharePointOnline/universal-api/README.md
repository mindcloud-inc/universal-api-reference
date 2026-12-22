# <img src="https://images.mindcloud.co/apps/icons/sharepoint-icon_1776192069750.png" alt="Microsoft SharePoint Online logo" width="28" height="28"> Microsoft SharePoint Online: Universal API

Access Microsoft SharePoint Online sites, document libraries, files, folders, lists, and list items through Microsoft Graph for organizational Microsoft 365 tenants.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/microsoftSharePointOnline/latest
- **Category:** Content & Files / Storage
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.microsoft.com/microsoft-365/sharepoint/collaboration
- **Vendor API docs:** https://learn.microsoft.com/en-us/graph/sharepoint-concept-overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Root Site](actions/get-root-site.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftSharePointOnline/actions/get-root-site/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Columns

| Action | Operation | Description |
| --- | --- | --- |
| [List List Columns](actions/list-list-columns.md) | read |  |

### Drive Items

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Drive Item](actions/delete-drive-item.md) | delete | Deletes a drive item from Microsoft SharePoint Online. |
| [Get Drive Item](actions/get-drive-item.md) | read | Retrieves a drive item from Microsoft SharePoint Online. |
| [List Drive Root Items](actions/list-drive-root-items.md) | read | Retrieves root drive items from Microsoft SharePoint Online. |
| [List Folder Items](actions/list-folder-items.md) | read | Retrieves folder items from Microsoft SharePoint Online. |
| [Search Drive Items](actions/search-drive-items.md) | read |  |

### Drives

| Action | Operation | Description |
| --- | --- | --- |
| [Get Drive](actions/get-drive.md) | read |  |
| [List Site Drives](actions/list-site-drives.md) | read | Retrieves drives from a site in Microsoft SharePoint Online. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Download File](actions/download-file.md) | read | Downloads a file from Microsoft SharePoint Online. |
| [Upload File](actions/upload-file.md) | create | Uploads a file to Microsoft SharePoint Online. |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create | Creates a folder in Microsoft SharePoint Online. |

### List Item Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Get List Item Fields](actions/get-list-item-fields.md) | read |  |

### List Items

| Action | Operation | Description |
| --- | --- | --- |
| [Create List Item](actions/create-list-item.md) | create | Creates a list item in Microsoft SharePoint Online. |
| [Delete List Item](actions/delete-list-item.md) | delete | Deletes a list item from Microsoft SharePoint Online. |
| [Get List Item](actions/get-list-item.md) | read | Retrieves a list item from Microsoft SharePoint Online. |
| [List List Items](actions/list-list-items.md) | read | Retrieves list items from Microsoft SharePoint Online. |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Get List](actions/get-list.md) | read | Retrieves a list from Microsoft SharePoint Online. |
| [List Site Lists](actions/list-site-lists.md) | read | Retrieves lists from a site in Microsoft SharePoint Online. |

### Permissions

| Action | Operation | Description |
| --- | --- | --- |
| [List Drive Item Permissions](actions/list-drive-item-permissions.md) | read |  |

### Sites

| Action | Operation | Description |
| --- | --- | --- |
| [Get Root Site](actions/get-root-site.md) | read | Retrieves the root site from Microsoft SharePoint Online. |
| [Get Site](actions/get-site.md) | read | Retrieves a site from Microsoft SharePoint Online. |
| [Get Site By Path](actions/get-site-by-path.md) | read |  |
| [List Subsites](actions/list-subsites.md) | read |  |
| [Search Sites](actions/search-sites.md) | read | Finds sites in Microsoft SharePoint Online by keyword. |

