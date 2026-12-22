# Extensiv 3PL Warehouse: Confirm Receivers

Confirms receivers in Extensiv 3PL Warehouse.

```
POST https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/confirm-receivers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Extensiv 3PL Warehouse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/confirm-receivers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/confirm-receivers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "message": "string",
      "receiverId": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number | Confirmation result identifier. |
| `message` | string | Provider status message. |
| `receiverId` | number | Confirmed receiver identifier. |
| `status` | string | Confirmation status. |

## Native endpoint

Through the native Extensiv 3PL Warehouse API, this operation is `POST /inventory/receivers/confirmer` (base URL `{{credentials.connection}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/confirm-receivers.md) for the provider-specific parameters and requirements.

