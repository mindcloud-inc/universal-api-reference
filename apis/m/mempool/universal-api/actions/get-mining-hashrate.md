# Mempool: Get Mining Hashrate

Retrieves network hashrate and difficulty from Mempool.

```
POST https://connect.mindcloud.co/v2/universal/apps/mempool/actions/get-mining-hashrate/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mempool `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mempool/actions/get-mining-hashrate/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "time_period": "3d"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mempool/actions/get-mining-hashrate/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "time_period": "3d"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `time_period` | string | yes | Hashrate aggregation period, such as 3d, 1w, 1m, 3m, 6m, or 1y. Default: `3d`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "currentDifficulty": 1,
      "currentHashrate": 1,
      "difficulty": [
        {}
      ],
      "hashrates": [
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
| `currentDifficulty` | number |  |
| `currentHashrate` | number |  |
| `difficulty` | array<object> |  |
| `hashrates` | array<object> |  |

## Native endpoint

Through the native Mempool API, this operation is `GET /v1/mining/hashrate/[:time_period]` (base URL `https://mempool.space/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-mining-hashrate.md) for the provider-specific parameters and requirements.

