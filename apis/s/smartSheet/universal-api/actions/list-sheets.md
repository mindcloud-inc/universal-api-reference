# Smartsheet: List Sheets

Retrieves sheets from Smartsheet.

```
POST https://connect.mindcloud.co/v2/universal/apps/smartSheet/actions/list-sheets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Smartsheet `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartSheet/actions/list-sheets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartSheet/actions/list-sheets/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `include` | string | no | Optional response elements to include in each sheet record. Example: `sheetVersion,source`. |
| `includeAll` | boolean | no |  |
| `modifiedSince` | date | no | Only return sheets modified on or after this date and time. |
| `numericDates` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "accessLevel": "string",
          "createdAt": "string",
          "id": 1,
          "modifiedAt": "string",
          "name": "Ava Chen",
          "permalink": "https://example.com"
        }
      ],
      "pageNumber": 1,
      "pageSize": 1,
      "totalCount": 1,
      "totalPages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].accessLevel` | string |  |
| `data[].createdAt` | string |  |
| `data[].id` | number |  |
| `data[].modifiedAt` | string |  |
| `data[].name` | string |  |
| `data[].permalink` | string |  |
| `pageNumber` | number |  |
| `pageSize` | number |  |
| `totalCount` | number |  |
| `totalPages` | number |  |

## Native endpoint

Through the native Smartsheet API, this operation is `GET /sheets` (base URL `https://api.smartsheet.com/2.0`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-sheets.md) for the provider-specific parameters and requirements.

