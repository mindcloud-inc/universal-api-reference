# New Relic: Get Key Transaction

Retrieves a key transaction from New Relic.

```
POST https://connect.mindcloud.co/v2/universal/apps/newRelic/actions/get-key-transaction/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a New Relic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/newRelic/actions/get-key-transaction/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "keyTransactionId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/newRelic/actions/get-key-transaction/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "keyTransactionId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `keyTransactionId` | number | yes | New Relic key transaction ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "key_transaction": {
        "application_summary": {
          "apdex_score": 1,
          "apdex_target": 1,
          "error_rate": 1,
          "response_time": 1,
          "throughput": 1
        },
        "id": 1,
        "links": {
          "application": 1
        },
        "name": "Ava Chen",
        "transaction_name": "Ava Chen"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `key_transaction.application_summary.apdex_score` | number |  |
| `key_transaction.application_summary.apdex_target` | number |  |
| `key_transaction.application_summary.error_rate` | number |  |
| `key_transaction.application_summary.response_time` | number |  |
| `key_transaction.application_summary.throughput` | number |  |
| `key_transaction.id` | number |  |
| `key_transaction.links.application` | number |  |
| `key_transaction.name` | string |  |
| `key_transaction.transaction_name` | string |  |

## Native endpoint

Through the native New Relic API, this operation is `GET /key_transactions/:keyTransactionId.json` (base URL `https://api.newrelic.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-key-transaction.md) for the provider-specific parameters and requirements.

