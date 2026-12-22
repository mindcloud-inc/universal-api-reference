# Diffchecker: Compare Excel Spreadsheets (Standard, Hide Unchanged, Data URLs)

Compares Excel spreadsheets in Diffchecker hiding unchanged rows and columns from data URLs.

```
POST https://connect.mindcloud.co/v2/universal/apps/diffchecker/actions/compare-excel-spreadsheets-standard-hide-unchanged-data-urls/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Diffchecker `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/diffchecker/actions/compare-excel-spreadsheets-standard-hide-unchanged-data-urls/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "leftSpreadsheet": "string",
    "rightSpreadsheet": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/diffchecker/actions/compare-excel-spreadsheets-standard-hide-unchanged-data-urls/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "leftSpreadsheet": "string",
      "rightSpreadsheet": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `leftSpreadsheet` | string | yes | Left spreadsheet as a data URL. |
| `rightSpreadsheet` | string | yes | Right spreadsheet as a data URL. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "columns": [
        {}
      ],
      "rows": [
        {}
      ],
      "stats": {},
      "table": [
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
| `columns` | array<object> | Column-level diff metadata. |
| `rows` | array<object> | Row-level diff metadata. |
| `stats` | object | Summary statistics for the spreadsheet diff. |
| `table` | array<object> | Cell-level diff output grouped by rows. |

## Native endpoint

Through the native Diffchecker API, this operation is `POST /excel` (base URL `https://api.diffchecker.com/public`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/compare-excel-spreadsheets-standard-hide-unchanged-data-urls.md) for the provider-specific parameters and requirements.

