# <img src="https://images.mindcloud.co/apps/icons/id-uk69wm-ys-logos_1773174570537.png" alt="Smartsheet logo" width="28" height="28"> Smartsheet: Universal API

Manage Smartsheet sheets, rows, workspaces, and dashboards

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/smartSheet/latest
- **Category:** Productivity / Project Management
- **Actions:** 29
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.smartsheet.com
- **Vendor API docs:** https://developers.smartsheet.com/api/smartsheet/openapi

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Row](actions/get-row.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartSheet/actions/get-row/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sheetId": 1,
    "rowId": 1
  }
}'
```

## Actions (29)

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Link Attachment on Sheet](actions/create-link-attachment-on-sheet.md) | create | Creates a link attachment on a Smartsheet sheet. |
| [List Sheet Attachments](actions/list-sheet-attachments.md) | read | Retrieves attachments from a Smartsheet sheet. |

### Column

| Action | Operation | Description |
| --- | --- | --- |
| [Create Column](actions/create-column.md) | create | Creates a new column in a Smartsheet sheet. |
| [Delete Column](actions/delete-column.md) | delete | Deletes an existing column from a Smartsheet sheet. |
| [List Columns](actions/list-columns.md) | read | Retrieves columns from a Smartsheet sheet. |
| [Update Column](actions/update-column.md) | update | Updates an existing column in a Smartsheet sheet. |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder in Workspace](actions/create-folder-in-workspace.md) | create | Creates a new folder in a Smartsheet workspace. |

### Folder Child

| Action | Operation | Description |
| --- | --- | --- |
| [List Folder Children](actions/list-folder-children.md) | read | Retrieves items in a Smartsheet folder. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [List Reports](actions/list-reports.md) | read | Retrieves reports from Smartsheet. |

### Row

| Action | Operation | Description |
| --- | --- | --- |
| [Copy Rows](actions/copy-rows.md) | create | Copies rows to another sheet in Smartsheet. |
| [Create Row](actions/create-row.md) | create | Creates a new row in a Smartsheet sheet. |
| [Delete Rows](actions/delete-rows.md) | delete | Deletes rows from a Smartsheet sheet. |
| [Get Row](actions/get-row.md) | read | Retrieves a row from a Smartsheet sheet. |
| [Move Rows](actions/move-rows.md) | update | Moves rows to another sheet in Smartsheet. |
| [Sort Sheet Rows](actions/sort-sheet-rows.md) | update | Sorts rows in a Smartsheet sheet. |
| [Update Row](actions/update-row.md) | update | Updates a row in a Smartsheet sheet. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Smartsheet](actions/search-smartsheet.md) | read | Finds matching items in Smartsheet by query. |

### Sheet

| Action | Operation | Description |
| --- | --- | --- |
| [Copy Sheet](actions/copy-sheet.md) | create | Creates a copy of a sheet in Smartsheet. |
| [Create Sheet](actions/create-sheet.md) | create | Creates a new sheet in Smartsheet. |
| [Create Sheet in Folder](actions/create-sheet-in-folder.md) | create | Creates a new sheet in a Smartsheet folder. |
| [Create Sheet in Workspace](actions/create-sheet-in-workspace.md) | create | Creates a new sheet in a Smartsheet workspace. |
| [Delete Sheet](actions/delete-sheet.md) | delete | Deletes an existing sheet from Smartsheet. |
| [Get Sheet](actions/get-sheet.md) | read | Retrieves a sheet from Smartsheet. |
| [List Sheets](actions/list-sheets.md) | read | Retrieves sheets from Smartsheet. |
| [Move Sheet](actions/move-sheet.md) | update | Moves a sheet in Smartsheet. |
| [Update Sheet](actions/update-sheet.md) | update | Updates an existing sheet in Smartsheet. |

### Sheet Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sheet Summary](actions/get-sheet-summary.md) | read | Retrieves a sheet summary from Smartsheet. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace](actions/get-workspace.md) | read | Retrieves a workspace from Smartsheet. |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves workspaces from Smartsheet. |

