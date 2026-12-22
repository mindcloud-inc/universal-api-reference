# Privy: Get Transaction By Reference ID

Finds transactions in Privy by reference ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/privy/actions/get-transaction-by-reference-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Privy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/privy/actions/get-transaction-by-reference-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "referenceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/privy/actions/get-transaction-by-reference-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "referenceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `referenceId` | string | yes | External reference ID for transaction lookup. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "transactions": [
        {
          "created_at": 1,
          "id": "string",
          "reference_id": "string",
          "status": "string",
          "transaction_hash": "string",
          "wallet_id": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `transactions[].created_at` | number |  |
| `transactions[].id` | string |  |
| `transactions[].reference_id` | string |  |
| `transactions[].status` | string |  |
| `transactions[].transaction_hash` | string |  |
| `transactions[].wallet_id` | string |  |

## Native endpoint

Through the native Privy API, this operation is `GET /v1/transactions` (base URL `https://api.privy.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-transaction-by-reference-id.md) for the provider-specific parameters and requirements.

