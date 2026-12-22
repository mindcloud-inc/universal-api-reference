# Flow Blockchain: Get Transaction Result

Retrieves a transaction result from Flow Blockchain.

```
POST https://connect.mindcloud.co/v2/universal/apps/flowBlockchain/actions/get-transaction-result/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Flow Blockchain `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flowBlockchain/actions/get-transaction-result/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "transactionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flowBlockchain/actions/get-transaction-result/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "transactionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `transactionId` | string | yes | Transaction ID whose result should be returned. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "block_id": "string",
      "computation_used": "string",
      "error_message": "string",
      "events": [
        {}
      ],
      "status": "string",
      "status_code": 1,
      "transaction_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `block_id` | string | Block ID containing the transaction result. |
| `computation_used` | string | Computation used by execution. |
| `error_message` | string | Execution error message when present. |
| `events` | array<object> | Events emitted by the transaction. |
| `status` | string | Transaction status. |
| `status_code` | number | Transaction status code. |
| `transaction_id` | string | Flow transaction ID. |

## Native endpoint

Through the native Flow Blockchain API, this operation is `GET /transaction_results/{transaction_id}` (base URL `https://rest-mainnet.onflow.org/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-transaction-result.md) for the provider-specific parameters and requirements.

