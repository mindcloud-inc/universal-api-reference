# SE Ranking Data: Get backlink metrics

Retrieves backlink metrics from SE Ranking Data.

```
POST https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/get-backlink-metrics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SE Ranking Data `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/get-backlink-metrics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "target": "seranking.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/get-backlink-metrics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "target": "seranking.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `target` | string | yes | Target domain or URL to analyze (for example: seranking.com). Example: `seranking.com`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "metrics": [
        {
          "backlinks": 1,
          "dofollowBacklinks": 1,
          "eduBacklinks": 1,
          "govBacklinks": 1,
          "ips": 1,
          "nofollowBacklinks": 1,
          "refdomains": 1,
          "subnets": 1,
          "target": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `metrics` | array<object> | Backlink metrics rows. |
| `metrics[].backlinks` | number |  |
| `metrics[].dofollowBacklinks` | number |  |
| `metrics[].eduBacklinks` | number |  |
| `metrics[].govBacklinks` | number |  |
| `metrics[].ips` | number |  |
| `metrics[].nofollowBacklinks` | number |  |
| `metrics[].refdomains` | number |  |
| `metrics[].subnets` | number |  |
| `metrics[].target` | string |  |

## Native endpoint

Through the native SE Ranking Data API, this operation is `GET /backlinks/metrics` (base URL `https://api.seranking.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-backlink-metrics.md) for the provider-specific parameters and requirements.

