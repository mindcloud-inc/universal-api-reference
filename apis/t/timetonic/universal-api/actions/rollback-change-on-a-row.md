# Timetonic: Rollback Change On A Row

Rolls back a row change in Timetonic.

```
POST https://connect.mindcloud.co/v2/universal/apps/timetonic/actions/rollback-change-on-a-row/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Timetonic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timetonic/actions/rollback-change-on-a-row/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bookOwner": "mindcloud",
    "rowId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timetonic/actions/rollback-change-on-a-row/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bookOwner": "mindcloud",
      "rowId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bookOwner` | string | yes | Default: `mindcloud`. |
| `categoryId` | string | no |  |
| `rowId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdVNB": "string",
      "req": "string",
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
| `req` | string |  |
| `status` | string |  |
| `transactionId` | string |  |

## Native endpoint

Through the native Timetonic API, this operation is `POST` (base URL `https://timetonic.com/live/api.php`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/rollback-change-on-a-row.md) for the provider-specific parameters and requirements.

