# <img src="https://images.mindcloud.co/apps/icons/hidrive_1776791956264.png" alt="HiDrive logo" width="28" height="28"> HiDrive: Universal API

HiDrive is STRATO's cloud storage service for managing files, folders, shares, uploads, snapshots, and account storage features through the HiDrive HTTP API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hidrive/latest
- **Category:** Content & Files / Storage
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.strato.de/cloud-speicher/hidrive/
- **Vendor API docs:** https://developer.hidrive.com/http-api-reference/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get App Info](actions/get-app-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hidrive/actions/get-app-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### App Info

| Action | Operation | Description |
| --- | --- | --- |
| [Get App Info](actions/get-app-info.md) | read | Retrieves app information from HiDrive. |

### Disabled Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Disabled Status](actions/get-disabled-status.md) | read | Retrieves the disabled status from HiDrive. |

### Feature

| Action | Operation | Description |
| --- | --- | --- |
| [Get Features](actions/get-features.md) | read | Retrieves feature information from HiDrive. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Copy File](actions/copy-file.md) | create | Copies a file in HiDrive. |
| [Delete File](actions/delete-file.md) | delete | Deletes a file from HiDrive. |
| [Move File](actions/move-file.md) | update | Moves a file in HiDrive. |
| [Rename File](actions/rename-file.md) | update | Renames a file in HiDrive. |

### File Download Url

| Action | Operation | Description |
| --- | --- | --- |
| [Get File Download URL](actions/get-file-download-url.md) | read | Retrieves a file download URL from HiDrive. |

### File Hash

| Action | Operation | Description |
| --- | --- | --- |
| [Get File Hashes](actions/get-file-hashes.md) | read | Retrieves file hashes from HiDrive. |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Copy Directory](actions/copy-directory.md) | create | Copies a directory in HiDrive. |
| [Create Directory](actions/create-directory.md) | create | Creates a new directory in HiDrive. |
| [Delete Directory](actions/delete-directory.md) | delete | Deletes a directory from HiDrive. |
| [List Directory](actions/list-directory.md) | read | Retrieves a directory from HiDrive. |
| [List Home Directory](actions/list-home-directory.md) | read | Retrieves the home directory from HiDrive. |
| [Move Directory](actions/move-directory.md) | update | Moves a directory in HiDrive. |
| [Rename Directory](actions/rename-directory.md) | update | Renames a directory in HiDrive. |

### Mail Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Create Mail Upload](actions/create-mail-upload.md) | create | Creates a new mail upload in HiDrive. |
| [Delete Mail Upload](actions/delete-mail-upload.md) | delete | Deletes a mail upload from HiDrive. |
| [List Mail Uploads](actions/list-mail-uploads.md) | read | Retrieves mail uploads from HiDrive. |
| [Update Mail Upload](actions/update-mail-upload.md) | update | Updates an existing mail upload in HiDrive. |

### Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get Metadata](actions/get-metadata.md) | read | Retrieves file metadata from HiDrive. |
| [Update Metadata](actions/update-metadata.md) | update | Updates file metadata in HiDrive. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Files](actions/search-files.md) | read | Finds files in HiDrive by search query. |

### Share

| Action | Operation | Description |
| --- | --- | --- |
| [Create Share](actions/create-share.md) | create | Creates a new share in HiDrive. |
| [Delete Share](actions/delete-share.md) | delete | Deletes a share from HiDrive. |
| [Get Share Info](actions/get-share-info.md) | read | Retrieves share information from HiDrive. |
| [List Shares](actions/list-shares.md) | read | Retrieves shares from HiDrive. |
| [Update Share](actions/update-share.md) | update | Updates an existing share in HiDrive. |

### Share Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create Share Link](actions/create-share-link.md) | create | Creates a new share link in HiDrive. |
| [Delete Share Link](actions/delete-share-link.md) | delete | Deletes a share link from HiDrive. |
| [Get Share Link Info](actions/get-share-link-info.md) | read | Retrieves share link information from HiDrive. |
| [List Share Links](actions/list-share-links.md) | read | Retrieves share links from HiDrive. |
| [Update Share Link](actions/update-share-link.md) | update | Updates an existing share link in HiDrive. |

### Share Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Create Share Upload](actions/create-share-upload.md) | create | Creates a new share upload in HiDrive. |
| [Delete Share Upload](actions/delete-share-upload.md) | delete | Deletes a share upload from HiDrive. |
| [List Share Uploads](actions/list-share-uploads.md) | read | Retrieves share uploads from HiDrive. |
| [Update Share Upload](actions/update-share-upload.md) | update | Updates an existing share upload in HiDrive. |

### Snapshot

| Action | Operation | Description |
| --- | --- | --- |
| [List Snapshots](actions/list-snapshots.md) | read | Retrieves snapshots from HiDrive. |

### Unique Identifier

| Action | Operation | Description |
| --- | --- | --- |
| [Get Unique Identifier](actions/get-unique-identifier.md) | read | Retrieves a unique identifier from HiDrive. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from HiDrive. |

