# Portfolio Optimizer: Asset Mean Returns



```
POST https://connect.mindcloud.co/v2/universal/apps/portfolioOptimizer/actions/asset-mean-returns/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Portfolio Optimizer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/portfolioOptimizer/actions/asset-mean-returns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/portfolioOptimizer/actions/asset-mean-returns/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "assets": [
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
| `assets` | array<object> | Assets with computed mean returns. |

## Native endpoint

Through the native Portfolio Optimizer API, this operation is `POST /v1/assets/returns/mean` (base URL `https://api.portfoliooptimizer.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/asset-mean-returns.md) for the provider-specific parameters and requirements.

