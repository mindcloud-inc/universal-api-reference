# <img src="https://images.mindcloud.co/apps/icons/google-drive-default_1779719589107.png" alt="Google Drive logo" width="28" height="28"> Google Drive: Universal API

Store files, share folders, collaborate on content, and manage access.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/googleDrive/latest
- **Category:** Content & Files / Storage
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://drive.google.com/
- **Vendor API docs:** https://developers.google.com/workspace/drive/api/reference/rest/v3

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Folders](actions/list-folders.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleDrive/actions/list-folders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (16)

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [List Documents](actions/list-documents.md) | read | Finds documents in Google Drive by query. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Copy File](actions/copy-file.md) | create | Creates a copy of a file in Google Drive. |
| [Create File](actions/create-file.md) | create | Creates a new file in Google Drive. |
| [Download File](actions/download-file.md) | read |  |
| [Export File](actions/export-file.md) | read | Exports a Google Workspace document from Google Drive. |
| [List Files](actions/list-files.md) | read | List all Files in your Google Drive. Does not return Folders. Optionally filter for a specific file. |
| [Move File](actions/move-file.md) | update | Move a File to a Folder. |
| [Trash File](actions/trash-file.md) | update |  |
| [Upload File](actions/upload-file.md) | create | Uploads a new file to Google Drive. |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create | Creates a new Folder in Google Drive. |
| [Get Parent Folder](actions/get-parent-folder.md) | read | Returns a Parent Folder for a File or Folder in Google Drive. |
| [List Folders](actions/list-folders.md) | read | Lists all Google Drive Folders. Optionally search folders you have access to in a Team Drive. |
| [List Shared Drives](actions/list-shared-drives.md) | read | Retrieves shared drives from Google Drive. |
| [Search Files and Folders](actions/search-files-and-folders.md) | read | Search Files & Folders in Google Drive. |

### Spreadsheet

| Action | Operation | Description |
| --- | --- | --- |
| [List Spreadsheets](actions/list-spreadsheets.md) | read | Finds spreadsheets in Google Drive by query. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Drive User (Auth)](actions/get-drive-user-auth.md) | read | Gets information about the authenticated user, the user's Drive, and system capabilities. |

