# Google Sheets: List Spreadsheet Rows

Retrieves rows from a Google Sheets worksheet.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleSheets/actions/list-spreadsheet-rows/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Sheets `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleSheets/actions/list-spreadsheet-rows/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "spreadsheetId": "Select a spreadsheet, or click {} to paste a spreadsheet ID",
    "worksheet": "Select a worksheet, or click {} to enter the worksheet name",
    "rows": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleSheets/actions/list-spreadsheet-rows/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "spreadsheetId": "Select a spreadsheet, or click {} to paste a spreadsheet ID",
      "worksheet": "Select a worksheet, or click {} to enter the worksheet name",
      "rows": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `spreadsheetId` | list<list> | yes | Select a spreadsheet from the list. If you do not see the spreadsheet, click {} and paste the spreadsheet ID from a List Spreadsheets step or directly from the Google Sheets URL. Example: `Select a spreadsheet, or click {} to paste a spreadsheet ID`. |
| `worksheet` | list<string> | yes | Select a worksheet from the list. If you do not see it, click {} and enter the worksheet tab name. You can get the exact name from a List Spreadsheet Worksheets step. Use the worksheet name, not the worksheet ID. Example: `Select a worksheet, or click {} to enter the worksheet name`. |
| `rows` | string | yes | Rows to fetch. Accepts: - Individual row numbers (e.g. 3) - Ranges (e.g. 3-5) - Comma-separated lists (e.g. 3, 4, 6) |

## Response

```json
{
  "success": true,
  "data": [
    {
      "majorDimension": "string",
      "range": "string",
      "values": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `majorDimension` | string |  |
| `range` | string |  |
| `values[]` | object |  |

## Native endpoint

Through the native Google Sheets API, this operation is `GET spreadsheets/:spreadsheetId/values:method` (base URL `https://sheets.googleapis.com/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-spreadsheet-rows.md) for the provider-specific parameters and requirements.

