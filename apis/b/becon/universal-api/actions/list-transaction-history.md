# Becon: List Transaction History

Retrieves BTC transaction history from Becon by address.

```
POST https://connect.mindcloud.co/v2/universal/apps/becon/actions/list-transaction-history/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Becon `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/becon/actions/list-transaction-history/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "address": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/becon/actions/list-transaction-history/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "address": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `address` | string | yes | Whitespace-separated wallet addresses to inspect. |
| `page` | string | no | Page number for paginated transaction history. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "string",
      "preset": "string",
      "status": "string",
      "sum": "string",
      "tag": "string",
      "transaction_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | string | Transaction creation timestamp. |
| `preset` | string | Store preset name. |
| `status` | string | Transaction confirmation status. |
| `sum` | string | Transferred amount. |
| `tag` | string | Store tag. |
| `transaction_id` | string | Blockchain transaction id. |

## Native endpoint

Through the native Becon API, this operation is `GET /v1/user/history` (base URL `https://external-api.bcon.global/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-transaction-history.md) for the provider-specific parameters and requirements.

