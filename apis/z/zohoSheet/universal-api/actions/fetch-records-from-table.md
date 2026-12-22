# Zoho Sheet: Fetch Records from Table

Retrieves records from a table in Zoho Sheet.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoSheet/actions/fetch-records-from-table/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Sheet `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoSheet/actions/fetch-records-from-table/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "resourceId": "string",
    "tableName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoSheet/actions/fetch-records-from-table/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "resourceId": "string",
      "tableName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `resourceId` | string | yes | The workbook resource ID. |
| `tableName` | string | yes | Name of the table whose records needs to be fetched |
| `criteriaJson` | string | no | Optional parameter. Can be used to filter records. Provide this value as a valid JSON string. |
| `criteriaPattern` | string | no | Required when more than 1 criteria is available under criteria_json |
| `columnNames` | string | no | Optional parameter. Can be used to read particular columns data. By default all the columns data will be available in response. Multiple column names must be separated by comma. |
| `renderOption` | string | no | Optional parameter. It defines how the value should be rendered. Possible options are formatted, unformatted, and formula. |
| `count` | number | no | Optional parameter. It denotes the number of records. |
| `isCaseSensitive` | boolean | no | Optional parameter. By default it is true. Can be set as false for case insensitive search. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `tableId` | string | no | Alternatively table_id can be used instead of table_name |

## Response

```json
{
  "success": true,
  "data": [
    {
      "method": "string",
      "records": [
        [
          {}
        ]
      ],
      "recordsCount": 1,
      "recordsEndIndex": 1,
      "recordsStartIndex": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `method` | string |  |
| `records[]` | array<object> |  |
| `records[].name` | string |  |
| `records[].qty` | number |  |
| `records[].rowIndex` | number |  |
| `records[].status` | string |  |
| `recordsCount` | number |  |
| `recordsEndIndex` | number |  |
| `recordsStartIndex` | number |  |
| `status` | string |  |

## Native endpoint

Through the native Zoho Sheet API, this operation is `POST /:resourceId` (base URL `https://sheet.zoho.com/api/v2/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fetch-records-from-table.md) for the provider-specific parameters and requirements.

