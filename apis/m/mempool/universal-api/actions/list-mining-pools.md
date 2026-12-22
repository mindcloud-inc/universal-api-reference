# Mempool: List Mining Pools

Retrieves mining pools from Mempool for a time period.

```
POST https://connect.mindcloud.co/v2/universal/apps/mempool/actions/list-mining-pools/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mempool `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mempool/actions/list-mining-pools/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "time_period": "1w"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mempool/actions/list-mining-pools/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "time_period": "1w"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `time_period` | string | yes | Mining pool aggregation period, such as 1w, 1m, 3m, 6m, or 1y. Default: `1w`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "blockCount": 1,
      "lastEstimatedHashrate": 1,
      "lastEstimatedHashrate1w": 1,
      "lastEstimatedHashrate3d": 1,
      "pools": [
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
| `blockCount` | number |  |
| `lastEstimatedHashrate` | number |  |
| `lastEstimatedHashrate1w` | number |  |
| `lastEstimatedHashrate3d` | number |  |
| `pools` | array<object> |  |

## Native endpoint

Through the native Mempool API, this operation is `GET /v1/mining/pools/[:time_period]` (base URL `https://mempool.space/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-mining-pools.md) for the provider-specific parameters and requirements.

