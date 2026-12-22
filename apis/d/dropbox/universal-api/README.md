# <img src="https://images.mindcloud.co/apps/icons/dropbox_1772821255542.png" alt="Dropbox logo" width="28" height="28"> Dropbox: Universal API

Store files, sync folders, share content, and manage links

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dropbox/latest
- **Category:** Content & Files / Storage
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.dropbox.com
- **Vendor API docs:** https://www.dropbox.com/developers/documentation/http/documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current Account](actions/get-current-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dropbox/actions/get-current-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (31)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves an account's details from Dropbox. |
| [Get Current Account](actions/get-current-account.md) | read | Retrieves the current account details from Dropbox. |

### Downloaded File

| Action | Operation | Description |
| --- | --- | --- |
| [Download File](actions/download-file.md) | read | Retrieves a file's contents from Dropbox. |

### File Member

| Action | Operation | Description |
| --- | --- | --- |
| [Add File Members](actions/add-file-members.md) | create | Adds members to a shared file in Dropbox. |

### File Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create File Request](actions/create-file-request.md) | create | Creates a file request in Dropbox. |
| [Get File Request](actions/get-file-request.md) | read | Retrieves a file request from Dropbox. |
| [List File Requests](actions/list-file-requests.md) | read | Retrieves file requests for the current user from Dropbox. |
| [Update File Request](actions/update-file-request.md) | update | Updates an existing file request in Dropbox. |

### File Revision

| Action | Operation | Description |
| --- | --- | --- |
| [List File Revisions](actions/list-file-revisions.md) | read | Retrieves revision history for a file from Dropbox. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Copy File or Folder](actions/copy-file-or-folder.md) | create | Creates a copy of a file or folder in Dropbox. |
| [Create Shared Link](actions/create-shared-link.md) | create | Creates a shared link in Dropbox, or returns an existing link. |
| [Delete File or Folder](actions/delete-file-or-folder.md) | delete | Deletes an existing file or folder from Dropbox. |
| [Move File or Folder](actions/move-file-or-folder.md) | update | Moves a file or folder in Dropbox. |
| [Restore File Revision](actions/restore-file-revision.md) | update | Restores a file revision in Dropbox. |
| [Revoke Shared Link](actions/revoke-shared-link.md) | delete | Deletes an existing shared link from Dropbox. |
| [Update Shared Link Settings](actions/update-shared-link-settings.md) | update | Updates shared link settings in Dropbox. |
| [Upload Binary File](actions/upload-binary-file.md) | create |  |
| [Upload File](actions/upload-file.md) | create | Uploads a new file to Dropbox. |

### Folder Cursor

| Action | Operation | Description |
| --- | --- | --- |
| [Get Latest Folder Cursor](actions/get-latest-folder-cursor.md) | read | Retrieves the latest cursor for a Dropbox folder. |

### Folder Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Continue Folder Listing](actions/continue-folder-listing.md) | read | Retrieves more Dropbox folder contents using a cursor. |
| [List Folder Contents](actions/list-folder-contents.md) | read | Retrieves the contents of a Dropbox folder. |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create | Creates a new folder in Dropbox. |

### Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get File or Folder Metadata](actions/get-file-or-folder-metadata.md) | read | Retrieves file or folder metadata from Dropbox. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Files and Folders](actions/search-files-and-folders.md) | read | Finds files and folders in Dropbox by search query. |

### Shared Folder

| Action | Operation | Description |
| --- | --- | --- |
| [List Shared Folders](actions/list-shared-folders.md) | read | Retrieves shared folders for the current user from Dropbox. |

### Shared Folder Member

| Action | Operation | Description |
| --- | --- | --- |
| [Add Shared Folder Members](actions/add-shared-folder-members.md) | create | Adds members to a shared folder in Dropbox. |
| [List Shared Folder Members](actions/list-shared-folder-members.md) | read | Retrieves members of a shared folder from Dropbox. |

### Shared Link

| Action | Operation | Description |
| --- | --- | --- |
| [Get Shared Link Metadata](actions/get-shared-link-metadata.md) | read | Retrieves metadata for a Dropbox shared link. |
| [List Shared Links](actions/list-shared-links.md) | read | Retrieves shared links for the current user from Dropbox. |

### Space Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Space Usage](actions/get-space-usage.md) | read | Retrieves account space usage from Dropbox. |

### Temporary Link

| Action | Operation | Description |
| --- | --- | --- |
| [Get Temporary Link](actions/get-temporary-link.md) | read | Retrieves a temporary download link from Dropbox. |

