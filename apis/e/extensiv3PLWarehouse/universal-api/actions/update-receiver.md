# Extensiv 3PL Warehouse: Update Receiver

Updates an existing receiver in Extensiv 3PL Warehouse.

```
POST https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/update-receiver/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Extensiv 3PL Warehouse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/update-receiver/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "receiverId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/update-receiver/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "receiverId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `receiverId` | number | yes | Extensiv receiver transaction identifier. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `detail` | string | no | Optional receiver detail level. |
| `itemDetail` | string | no | Optional receiver item detail level. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "externalId": "string",
      "poNum": "string",
      "receiverId": 1,
      "referenceNum": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `externalId` | string | External receiver identifier. |
| `poNum` | string | Related purchase order number. |
| `receiverId` | number | Updated receiver identifier. |
| `referenceNum` | string | Receiver reference number. |
| `status` | string | Receiver status. |

## Native endpoint

Through the native Extensiv 3PL Warehouse API, this operation is `PUT /inventory/receivers/{receiver_id}` (base URL `{{credentials.connection}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-receiver.md) for the provider-specific parameters and requirements.

