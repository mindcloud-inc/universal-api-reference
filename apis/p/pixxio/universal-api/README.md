# <img src="https://images.mindcloud.co/apps/icons/pixxio_1776097746369.png" alt="pixx.io logo" width="28" height="28"> pixx.io: Universal API

Digital asset management and media storage platform for files, folders, collections, shares, metadata, users, and permissions.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pixxio/latest
- **Category:** Content & Files / Storage
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://pixx.io
- **Vendor API docs:** https://api.pixxio.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pixxio/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Collection

| Action | Operation | Description |
| --- | --- | --- |
| [Create Collection](actions/create-collection.md) | create | Creates a new collection in your pixx.io workspace. |
| [Get Collection](actions/get-collection.md) | read | Retrieves a collection from your pixx.io workspace. |
| [List Collections](actions/list-collections.md) | read | Retrieves collections from your pixx.io workspace. |

### Custom Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get Custom Metadata](actions/get-custom-metadata.md) | read | Retrieves a custom metadata field from your pixx.io workspace. |
| [List Custom Metadata](actions/list-custom-metadata.md) | read | Retrieves custom metadata fields from your pixx.io workspace. |

### Direct Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create Direct Link](actions/create-direct-link.md) | create | Creates a new direct link in your pixx.io workspace. |
| [Get Direct Link](actions/get-direct-link.md) | read | Retrieves a direct link from your pixx.io workspace. |
| [List Direct Links](actions/list-direct-links.md) | read | Retrieves direct links from your pixx.io workspace. |

### Directory

| Action | Operation | Description |
| --- | --- | --- |
| [Get Directory](actions/get-directory.md) | read | Retrieves a directory from your pixx.io workspace. |
| [List Directories](actions/list-directories.md) | read | Retrieves directories from your pixx.io workspace. |
| [List Directory Tree](actions/list-directory-tree.md) | read | Retrieves the directory tree from your pixx.io workspace. |

### External Share

| Action | Operation | Description |
| --- | --- | --- |
| [Create External Share](actions/create-external-share.md) | create | Creates a new external share in your pixx.io workspace. |
| [Get External Share](actions/get-external-share.md) | read | Retrieves an external share from your pixx.io workspace. |
| [List External Shares](actions/list-external-shares.md) | read | Retrieves external shares from your pixx.io workspace. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Download File](actions/download-file.md) | read | Downloads a converted file from your pixx.io workspace. |
| [Download Files](actions/download-files.md) | read | Downloads converted files from your pixx.io workspace. |
| [Get File](actions/get-file.md) | read | Retrieves a file from your pixx.io workspace. |
| [List Files](actions/list-files.md) | read | Retrieves files from your pixx.io workspace. |

### File State

| Action | Operation | Description |
| --- | --- | --- |
| [Get File State](actions/get-file-state.md) | read | Retrieves a file state from your pixx.io workspace. |
| [List File States](actions/list-file-states.md) | read | Retrieves file states from your pixx.io workspace. |

### Important Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [List Important Metadata](actions/list-important-metadata.md) | read | Retrieves important metadata from your pixx.io workspace. |

### Internal Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [List Internal Metadata](actions/list-internal-metadata.md) | read | Retrieves internal metadata from your pixx.io workspace. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job](actions/get-job.md) | read | Retrieves a job from your pixx.io workspace. |

### Keyword

| Action | Operation | Description |
| --- | --- | --- |
| [Download Keywords CSV](actions/download-keywords-csv.md) | read | Downloads keywords as a CSV from your pixx.io workspace. |
| [List Keywords](actions/list-keywords.md) | read | Retrieves keywords from your pixx.io workspace. |

### Permission Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Permission Group](actions/get-permission-group.md) | read | Retrieves a permission group from your pixx.io workspace. |
| [List Permission Groups](actions/list-permission-groups.md) | read | Retrieves permission groups from your pixx.io workspace. |

### Portal

| Action | Operation | Description |
| --- | --- | --- |
| [List Portals](actions/list-portals.md) | read | Retrieves portals from your pixx.io workspace. |

### Standard Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [List Standard Metadata](actions/list-standard-metadata.md) | read | Retrieves standard metadata from your pixx.io workspace. |

### Synonym

| Action | Operation | Description |
| --- | --- | --- |
| [Download Synonyms CSV](actions/download-synonyms-csv.md) | read | Downloads synonyms as a CSV from your pixx.io workspace. |
| [List Synonyms](actions/list-synonyms.md) | read | Retrieves synonyms from your pixx.io workspace. |

### Synonym Column

| Action | Operation | Description |
| --- | --- | --- |
| [List Synonym Columns](actions/list-synonym-columns.md) | read | Retrieves synonym columns from your pixx.io workspace. |

### Upload Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create Upload Link](actions/create-upload-link.md) | create | Creates a new upload link in your pixx.io workspace. |
| [Get Upload Link](actions/get-upload-link.md) | read | Retrieves an upload link from your pixx.io workspace. |
| [Get Upload Link Basic Info](actions/get-upload-link-basic-info.md) | read | Retrieves basic upload link info from your pixx.io workspace. |
| [List Upload Links](actions/list-upload-links.md) | read | Retrieves upload links from your pixx.io workspace. |

### Upload Link User

| Action | Operation | Description |
| --- | --- | --- |
| [List Upload Link Users](actions/list-upload-link-users.md) | read | Retrieves upload link users from your pixx.io workspace. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from your pixx.io workspace. |
| [Get User](actions/get-user.md) | read | Retrieves a user from your pixx.io workspace. |
| [List Users](actions/list-users.md) | read | Retrieves users from your pixx.io workspace. |

