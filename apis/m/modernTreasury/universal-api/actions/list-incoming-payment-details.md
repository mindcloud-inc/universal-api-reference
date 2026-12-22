# Modern Treasury: List Incoming Payment Details

Retrieves incoming payment details from Modern Treasury.

```
POST https://connect.mindcloud.co/v2/universal/apps/modernTreasury/actions/list-incoming-payment-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Modern Treasury `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/modernTreasury/actions/list-incoming-payment-details/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/modernTreasury/actions/list-incoming-payment-details/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "internalAccountId": "string",
      "ledgerTransactionId": "string",
      "liveMode": true,
      "object": "string",
      "transactionId": "string",
      "transactionLineItemId": "string",
      "type": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "virtualAccount": {},
      "virtualAccountId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `id` | string |  |
| `internalAccountId` | string |  |
| `ledgerTransactionId` | string |  |
| `liveMode` | boolean |  |
| `object` | string |  |
| `transactionId` | string |  |
| `transactionLineItemId` | string |  |
| `type` | string |  |
| `updatedAt` | date |  |
| `virtualAccount` | object |  |
| `virtualAccountId` | string |  |

## Native endpoint

Through the native Modern Treasury API, this operation is `GET /incoming_payment_details` (base URL `https://app.moderntreasury.com/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-incoming-payment-details.md) for the provider-specific parameters and requirements.

