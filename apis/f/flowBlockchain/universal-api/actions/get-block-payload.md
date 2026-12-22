# Flow Blockchain: Get Block Payload

Retrieves a block payload from Flow Blockchain.

```
POST https://connect.mindcloud.co/v2/universal/apps/flowBlockchain/actions/get-block-payload/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Flow Blockchain `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flowBlockchain/actions/get-block-payload/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flowBlockchain/actions/get-block-payload/run', {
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
| `id` | string | yes | Block ID whose payload should be returned. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "block_seals": [
        {}
      ],
      "collection_guarantees": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `block_seals` | array<object> | Block seals included in the block payload. |
| `collection_guarantees` | array<object> | Collection guarantees included in the block payload. |

## Native endpoint

Through the native Flow Blockchain API, this operation is `GET /blocks/{id}/payload` (base URL `https://rest-mainnet.onflow.org/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-block-payload.md) for the provider-specific parameters and requirements.

