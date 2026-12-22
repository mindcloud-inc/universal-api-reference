# Smartsheet: Delete Rows

Deletes rows from a Smartsheet sheet.

```
POST https://connect.mindcloud.co/v2/universal/apps/smartSheet/actions/delete-rows/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Smartsheet `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartSheet/actions/delete-rows/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sheetId": 1,
    "ids": "123,456"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartSheet/actions/delete-rows/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sheetId": 1,
      "ids": "123,456"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sheetId` | number | yes |  |
| `ids` | string | yes | Example: `123,456`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ignoreRowsNotFound` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "result": [
        1
      ],
      "resultCode": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |
| `result[]` | number |  |
| `resultCode` | number |  |

## Native endpoint

Through the native Smartsheet API, this operation is `DELETE /sheets/:sheetId/rows` (base URL `https://api.smartsheet.com/2.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-rows.md) for the provider-specific parameters and requirements.

