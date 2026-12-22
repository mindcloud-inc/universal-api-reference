# Becon: Get Transaction

Retrieves a transaction from Becon by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/becon/actions/get-transaction/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Becon `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/becon/actions/get-transaction/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "txid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/becon/actions/get-transaction/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "txid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `txid` | string | yes | Blockchain transaction id to fetch. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "string",
      "created_at": "string",
      "id": 1,
      "log_line": "string",
      "status": "string",
      "sum": "string",
      "transaction_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string | Receiving address. |
| `created_at` | string | Transaction creation timestamp. |
| `id` | number | Internal transaction id. |
| `log_line` | string | Callback log line URL. |
| `status` | string | Transaction confirmation status. |
| `sum` | string | Transferred amount. |
| `transaction_id` | string | Blockchain transaction id. |

## Native endpoint

Through the native Becon API, this operation is `GET /v1/transactions/:txid` (base URL `https://external-api.bcon.global/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-transaction.md) for the provider-specific parameters and requirements.

