# <img src="https://images.mindcloud.co/apps/icons/sea-table_1774026796548.png" alt="SeaTable logo" width="28" height="28"> SeaTable: Universal API

Manage SeaTable bases, records, views, columns, files, and snapshots

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/seaTable/latest
- **Category:** IT Operations / Database
- **Actions:** 63
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://seatable.com
- **Vendor API docs:** https://api.seatable.com/reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Base Token With API Token](actions/get-base-token-with-api-token.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seaTable/actions/get-base-token-with-api-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (63)

### A Base Asset

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Base Asset](actions/delete-base-asset.md) | delete | Deletes an asset from a SeaTable base. |

### Auto Link Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Auto Links](actions/create-auto-links.md) | create | Creates automatic row links in a SeaTable base. |
| [Get Auto Link Task](actions/get-auto-link-task.md) | read | Retrieves an auto link task from SeaTable. |

### Base Activity Log

| Action | Operation | Description |
| --- | --- | --- |
| [Get Base Activity Log](actions/get-base-activity-log.md) | read | Retrieves the activity log for a SeaTable base. |

### Base Asset

| Action | Operation | Description |
| --- | --- | --- |
| [Get File Download Link](actions/get-file-download-link.md) | read | Retrieves a download link for a SeaTable file. |
| [Upload File Or Image](actions/upload-file-or-image.md) | create | Uploads a file or image to SeaTable. |

### Base Big Data Operations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Base Big Data Operations](actions/get-base-big-data-operations.md) | read | Retrieves big data operations for a SeaTable base. |

### Base Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get Metadata](actions/get-metadata.md) | read | Retrieves metadata for a SeaTable base. |

### Base Notifications

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Base Notifications](actions/delete-base-notifications.md) | delete | Deletes notifications from a SeaTable base. |
| [List Base Notifications](actions/list-base-notifications.md) | read | Lists notifications for a SeaTable base. |

### Base Notifications As Seen

| Action | Operation | Description |
| --- | --- | --- |
| [Mark Base Notifications as Seen](actions/mark-base-notifications-as-seen.md) | update | Marks all notifications as seen in a SeaTable base. |

### Base Token

| Action | Operation | Description |
| --- | --- | --- |
| [Get Base Token With API Token](actions/get-base-token-with-api-token.md) | read | Retrieves a SeaTable base token with an API token. |

### Base Upload Link

| Action | Operation | Description |
| --- | --- | --- |
| [Get Base Upload Link](actions/get-base-upload-link.md) | read | Retrieves an upload link for a SeaTable base asset. |

### Big Data Operations

| Action | Operation | Description |
| --- | --- | --- |
| [Restore Big Data Operations](actions/restore-big-data-operations.md) | update | Restores big data operations in a SeaTable base. |

### Big Data Row

| Action | Operation | Description |
| --- | --- | --- |
| [Move Rows To Normal Backend](actions/move-rows-to-normal-backend.md) | update | Moves rows back to a SeaTable normal backend. |

### Collaborator

| Action | Operation | Description |
| --- | --- | --- |
| [List Collaborators](actions/list-collaborators.md) | read | Lists collaborators for a SeaTable base. |

### Column

| Action | Operation | Description |
| --- | --- | --- |
| [Append Columns](actions/append-columns.md) | create | Creates multiple columns in a SeaTable base. |
| [Delete Column](actions/delete-column.md) | delete | Deletes a column from a SeaTable base. |
| [Insert Column](actions/insert-column.md) | create | Creates a column in a SeaTable base. |
| [List Columns](actions/list-columns.md) | read | Lists columns in a SeaTable base. |
| [Update Column](actions/update-column.md) | update | Updates a column in a SeaTable base. |

### Column Cascade Setting

| Action | Operation | Description |
| --- | --- | --- |
| [Update Column Cascade Settings](actions/update-column-cascade-settings.md) | update | Updates column cascade settings in a SeaTable base. |

### Comments Within Days

| Action | Operation | Description |
| --- | --- | --- |
| [List Comments Within Days](actions/list-comments-within-days.md) | read | Lists comments from a SeaTable base within specific days. |

### File Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get File Metadata](actions/get-file-metadata.md) | read | Retrieves metadata for a file in a SeaTable custom folder. |

### Files From Folder

| Action | Operation | Description |
| --- | --- | --- |
| [List Files from Folder](actions/list-files-from-folder.md) | read | Lists files from a SeaTable custom folder. |

### Folder File

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Base Asset In Custom Folder](actions/delete-base-asset-in-custom-folder.md) | delete | Deletes an asset from a SeaTable custom folder. |
| [Get Custom Folder Download Link](actions/get-custom-folder-download-link.md) | read | Retrieves a download link for a SeaTable custom folder. |

### Folder Upload Link

| Action | Operation | Description |
| --- | --- | --- |
| [Get Custom Folder Upload Link](actions/get-custom-folder-upload-link.md) | read | Retrieves an upload link for a SeaTable custom folder. |

### Notification Read/unread

| Action | Operation | Description |
| --- | --- | --- |
| [Mark Notification Read/Unread](actions/mark-notification-read-unread.md) | update | Marks a SeaTable notification as read or unread. |

### Number Of Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Number of Comments](actions/get-number-of-comments.md) | read | Retrieves the number of comments in a SeaTable base. |

### Row

| Action | Operation | Description |
| --- | --- | --- |
| [Append Rows](actions/append-rows.md) | create | Creates rows in a SeaTable base. |
| [Delete Rows](actions/delete-rows.md) | delete | Deletes rows from a SeaTable base. |
| [Get Row](actions/get-row.md) | read | Retrieves a row from a SeaTable base. |
| [List Rows](actions/list-rows.md) | read | Lists rows from a SeaTable base. |
| [Update Rows](actions/update-rows.md) | update | Updates rows in a SeaTable base. |

### Row Activities

| Action | Operation | Description |
| --- | --- | --- |
| [List Row Activities](actions/list-row-activities.md) | read | Lists row activities in a SeaTable base. |

### Row Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Comment](actions/delete-comment.md) | delete | Deletes a comment from a SeaTable base. |
| [Get Comment](actions/get-comment.md) | read | Retrieves a comment from a SeaTable base. |
| [List Row Comments](actions/list-row-comments.md) | read | Lists row comments in a SeaTable base. |

### Row Comment Count

| Action | Operation | Description |
| --- | --- | --- |
| [Get Row Comments Count](actions/get-row-comments-count.md) | read | Retrieves the row comment count for a SeaTable base. |

### Row Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create Row Links](actions/create-row-links.md) | create | Creates row links in a SeaTable base. |
| [Delete Row Links](actions/delete-row-links.md) | delete | Deletes row links from a SeaTable base. |
| [List Row Links](actions/list-row-links.md) | read | Lists row links in a SeaTable base. |
| [Update Row Links](actions/update-row-links.md) | update | Updates row links in a SeaTable base. |

### Row Lock

| Action | Operation | Description |
| --- | --- | --- |
| [Lock Rows](actions/lock-rows.md) | update | Locks rows in a SeaTable base. |
| [Unlock Rows](actions/unlock-rows.md) | update | Unlocks rows in a SeaTable base. |

### Rows Into Big Data Backend

| Action | Operation | Description |
| --- | --- | --- |
| [Add Rows Into Big Data Backend](actions/add-rows-into-big-data-backend.md) | create | Adds rows to a SeaTable big data backend. |

### Rows To Big Data Backend

| Action | Operation | Description |
| --- | --- | --- |
| [Move Rows To Big Data Backend](actions/move-rows-to-big-data-backend.md) | update | Moves rows to a SeaTable big data backend. |

### Select Option

| Action | Operation | Description |
| --- | --- | --- |
| [Add Single/Multiple Select Options](actions/add-single-multiple-select-options.md) | create | Creates single or multiple select options in SeaTable. |
| [Delete Single/Multiple Select Options](actions/delete-single-multiple-select-options.md) | delete | Deletes single or multiple select options from SeaTable. |
| [Update Single/Multiple Select Options](actions/update-single-multiple-select-options.md) | update | Updates single or multiple select options in SeaTable. |

### Snapshot

| Action | Operation | Description |
| --- | --- | --- |
| [Create Snapshot](actions/create-snapshot.md) | create | Creates a snapshot of a SeaTable base. |

### Sql Query Result

| Action | Operation | Description |
| --- | --- | --- |
| [Query SeaTable With SQL](actions/query-seatable-with-sql.md) | read | Queries a SeaTable base with SQL. |

### Table

| Action | Operation | Description |
| --- | --- | --- |
| [Create Table](actions/create-table.md) | create | Creates a table in a SeaTable base. |
| [Delete Table](actions/delete-table.md) | delete | Deletes a table from a SeaTable base. |
| [Duplicate Table](actions/duplicate-table.md) | create | Duplicates a table in a SeaTable base. |
| [Rename Table](actions/rename-table.md) | update | Renames a table in a SeaTable base. |

### Toast Notification

| Action | Operation | Description |
| --- | --- | --- |
| [Send Toast Notification](actions/send-toast-notification.md) | create | Sends a toast notification in a SeaTable base. |

### View

| Action | Operation | Description |
| --- | --- | --- |
| [Create View](actions/create-view.md) | create | Creates a view in a SeaTable base. |
| [Delete View](actions/delete-view.md) | delete | Deletes a view from a SeaTable base. |
| [Get View](actions/get-view.md) | read | Retrieves a view from a SeaTable base. |
| [List Views](actions/list-views.md) | read | Lists views in a SeaTable base. |
| [Update View](actions/update-view.md) | update | Updates a view in a SeaTable base. |

