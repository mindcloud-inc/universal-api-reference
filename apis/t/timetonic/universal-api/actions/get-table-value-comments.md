# Timetonic: Get Table Value Comments

Retrieves comments for a table value from Timetonic.

```
POST https://connect.mindcloud.co/v2/universal/apps/timetonic/actions/get-table-value-comments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Timetonic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timetonic/actions/get-table-value-comments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bookOwner": "mindcloud",
    "rowId": "147159056",
    "fieldId": "8729209"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timetonic/actions/get-table-value-comments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bookOwner": "mindcloud",
      "rowId": "147159056",
      "fieldId": "8729209"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bookOwner` | string | yes | Book owner containing the row. Default: `mindcloud`. Example: `mindcloud`. |
| `rowId` | string | yes | Row identifier containing the field value. Example: `147159056`. |
| `fieldId` | string | yes | Field identifier whose comments should be fetched. Example: `8729209`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdVNB": "string",
      "data": {},
      "fieldId": 1,
      "req": "string",
      "rowId": 1,
      "sstamp": 1,
      "status": "string",
      "transactionId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdVNB` | string |  |
| `data` | object |  |
| `fieldId` | number |  |
| `req` | string |  |
| `rowId` | number |  |
| `sstamp` | number |  |
| `status` | string |  |
| `transactionId` | string |  |

## Native endpoint

Through the native Timetonic API, this operation is `POST` (base URL `https://timetonic.com/live/api.php`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-table-value-comments.md) for the provider-specific parameters and requirements.

