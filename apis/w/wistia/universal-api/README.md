# <img src="https://images.mindcloud.co/apps/icons/images-1_1773760870917.png" alt="Wistia logo" width="28" height="28"> Wistia: Universal API

Manage Wistia videos, folders, captions, and analytics

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/wistia/latest
- **Category:** Marketing
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://wistia.com
- **Vendor API docs:** https://docs.wistia.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current Account](actions/get-current-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wistia/actions/get-current-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Background Job

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Media](actions/archive-media.md) | update | Archives one or more media items in Wistia. |
| [Move Media](actions/move-media.md) | update | Moves media to another Wistia folder or subfolder. |
| [Restore Media](actions/restore-media.md) | update | Restores archived media to your Wistia account. |
| [Show Background Job Status](actions/show-background-job-status.md) | read | Retrieves the status of a Wistia background job. |

### Caption

| Action | Operation | Description |
| --- | --- | --- |
| [Create Captions](actions/create-captions.md) | create | Adds captions to a Wistia media item. |
| [Delete Captions](actions/delete-captions.md) | delete | Deletes captions for a Wistia media language. |
| [List Captions by Media](actions/list-captions-by-media.md) | read | Retrieves captions for a Wistia media item. |
| [Show Captions](actions/show-captions.md) | read | Retrieves captions for a Wistia media in one language. |
| [Update Captions](actions/update-captions.md) | update | Updates captions for a Wistia media language. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Account](actions/get-current-account.md) | read | Retrieves the current Wistia account details. |

### Customization

| Action | Operation | Description |
| --- | --- | --- |
| [Show Customizations](actions/show-customizations.md) | read | Retrieves customizations for a Wistia media item. |
| [Update Customizations](actions/update-customizations.md) | update | Updates customizations for a Wistia media item. |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create | Creates a new folder in Wistia. |
| [Create Subfolder](actions/create-subfolder.md) | create | Creates a new subfolder in a Wistia folder. |
| [Delete Folder](actions/delete-folder.md) | delete | Deletes an existing folder from Wistia. |
| [Delete Subfolder](actions/delete-subfolder.md) | delete | Deletes a subfolder from a Wistia folder. |
| [Get Folder](actions/get-folder.md) | read | Retrieves a single folder from Wistia. |
| [List Folders](actions/list-folders.md) | read | Retrieves folders from the Wistia account. |
| [List Subfolders](actions/list-subfolders.md) | read | Retrieves subfolders from a Wistia folder. |
| [Update Folder](actions/update-folder.md) | update | Updates an existing folder in Wistia. |
| [Update Subfolder](actions/update-subfolder.md) | update | Updates an existing subfolder in Wistia. |

### Media

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Media](actions/delete-media.md) | delete | Deletes an existing media item from Wistia. |
| [List Media](actions/list-media.md) | read | Retrieves media from the Wistia account. |
| [Show Media](actions/show-media.md) | read | Retrieves a media item from Wistia. |
| [Swap Media](actions/swap-media.md) | update | Swaps one Wistia media item with another. |
| [Translate Media](actions/translate-media.md) | create | Translates the transcript for a Wistia media item. |
| [Update Media](actions/update-media.md) | update | Updates an existing media item in Wistia. |
| [Upload Or Import Media](actions/upload-or-import-media.md) | create | Uploads a media file to Wistia or imports one by URL. |

### Media Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Media Aggregated Stats](actions/get-media-aggregated-stats.md) | read | Retrieves aggregated stats for a Wistia media item. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Wistia](actions/search-wistia.md) | read | Finds folders, media, and webinars in Wistia. |

