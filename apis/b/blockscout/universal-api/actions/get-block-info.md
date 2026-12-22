# Blockscout: Get Block Info

Retrieves details for a specific block from Blockscout.

```
POST https://connect.mindcloud.co/v2/universal/apps/blockscout/actions/get-block-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Blockscout `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blockscout/actions/get-block-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "block_hash_or_number_param": "150722206"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blockscout/actions/get-block-info/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "block_hash_or_number_param": "150722206"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `chain_id` | string | no | Default: `10`. |
| `block_hash_or_number_param` | string | yes | Block number or hash to retrieve. Default: `150722206`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "hash": "string",
      "height": 1,
      "timestamp": "2026-05-07T12:00:00.000Z",
      "transactions_count": 1,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `hash` | string |  |
| `height` | number |  |
| `timestamp` | date |  |
| `transactions_count` | number |  |
| `type` | string |  |

## Native endpoint

Through the native Blockscout API, this operation is `GET /:chain_id/api/v2/blocks/:block_hash_or_number_param` (base URL `https://api.blockscout.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-block-info.md) for the provider-specific parameters and requirements.

