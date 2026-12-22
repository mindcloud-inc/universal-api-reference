# <img src="https://images.mindcloud.co/apps/icons/google-sheets-logo-512px_1781814064500.png" alt="Google Sheets logo" width="28" height="28"> Google Sheets: Universal API

Build spreadsheets, analyze data, collaborate in real time, and visualize insights.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/googleSheets/latest
- **Category:** IT Operations / Database
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.google.com/sheets

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Spreadsheets](actions/list-spreadsheets.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleSheets/actions/list-spreadsheets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (15)

### Cell

| Action | Operation | Description |
| --- | --- | --- |
| [Update Cell](actions/update-cell.md) | update | Updates a cell in a Google Sheets worksheet. |

### Column

| Action | Operation | Description |
| --- | --- | --- |
| [List Spreadsheet Columns](actions/list-spreadsheet-columns.md) | read | Retrieves columns from a Google Sheets worksheet. |

### Row

| Action | Operation | Description |
| --- | --- | --- |
| [Append Rows](actions/append-rows.md) | create | Appends rows to a Google Sheets worksheet. |
| [Clear Row](actions/clear-row.md) | delete | Clears row contents in Google Sheets while keeping rows intact. |
| [Create Row](actions/create-row.md) | create | Creates a new row in a Google Sheets worksheet. |
| [Delete Row](actions/delete-row.md) | delete | Deletes a row from a Google Sheets worksheet. |
| [Delete Rows](actions/delete-rows.md) | delete | Deletes multiple rows from a Google Sheets worksheet. |
| [List Spreadsheet Rows](actions/list-spreadsheet-rows.md) | read | Retrieves rows from a Google Sheets worksheet. |
| [Update Spreadsheet Row](actions/update-spreadsheet-row.md) | update | Updates a row in a Google Sheets worksheet. |

### Spreadsheet

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Update Spreadsheet Values](actions/batch-update-spreadsheet-values.md) | update | Updates explicit A1 ranges in Google Sheets. |
| [Create Spreadsheet](actions/create-spreadsheet.md) | create | Creates a new spreadsheet in Google Sheets. |
| [Create Worksheet](actions/create-worksheet.md) | create | Creates a new worksheet in Google Sheets. |
| [Get Spreadsheet Metadata](actions/get-spreadsheet-metadata.md) | read | Retrieves spreadsheet metadata from Google Sheets. |
| [List Spreadsheets](actions/list-spreadsheets.md) | read | Retrieves accessible Google Sheets files from Google Drive. |

### Worksheets

| Action | Operation | Description |
| --- | --- | --- |
| [List Spreadsheet Worksheets](actions/list-spreadsheet-worksheets.md) | read | Retrieves worksheets from a Google Sheets spreadsheet. |

