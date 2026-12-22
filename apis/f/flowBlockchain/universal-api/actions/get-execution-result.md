# Flow Blockchain: Get Execution Result

Retrieves an execution result from Flow Blockchain.

```
POST https://connect.mindcloud.co/v2/universal/apps/flowBlockchain/actions/get-execution-result/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Flow Blockchain `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flowBlockchain/actions/get-execution-result/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flowBlockchain/actions/get-execution-result/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Execution result ID to fetch. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_links": {},
      "block_id": "string",
      "chunks": [
        {}
      ],
      "events": [
        {}
      ],
      "id": "string",
      "previous_result_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_links` | object | Flow API resource links. |
| `block_id` | string | Block ID for the execution result. |
| `chunks` | array<object> | Execution chunks. |
| `events` | array<object> | Events included in the execution result. |
| `id` | string | Flow execution result ID. |
| `previous_result_id` | string | Previous execution result ID. |

## Native endpoint

Through the native Flow Blockchain API, this operation is `GET /execution_results/{id}` (base URL `https://rest-mainnet.onflow.org/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-execution-result.md) for the provider-specific parameters and requirements.

