# Mempool: Get Mining Pool

Retrieves mining pool details from Mempool.

```
POST https://connect.mindcloud.co/v2/universal/apps/mempool/actions/get-mining-pool/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mempool `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mempool/actions/get-mining-pool/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "slug": "foundryusa"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mempool/actions/get-mining-pool/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "slug": "foundryusa"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `slug` | string | yes | Mempool mining pool slug, such as foundryusa. Default: `foundryusa`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "avgBlockHealth": 1,
      "blockCount": {},
      "blockShare": {},
      "estimatedHashrate": 1,
      "pool": {},
      "reportedHashrate": 1,
      "totalReward": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avgBlockHealth` | number |  |
| `blockCount` | object |  |
| `blockShare` | object |  |
| `estimatedHashrate` | number |  |
| `pool` | object |  |
| `reportedHashrate` | number |  |
| `totalReward` | string |  |

## Native endpoint

Through the native Mempool API, this operation is `GET /v1/mining/pool/[:slug]` (base URL `https://mempool.space/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-mining-pool.md) for the provider-specific parameters and requirements.

