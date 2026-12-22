# Portfolio Optimizer: Portfolio Sharpe Ratio



```
POST https://connect.mindcloud.co/v2/universal/apps/portfolioOptimizer/actions/portfolio-sharpe-ratio/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Portfolio Optimizer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/portfolioOptimizer/actions/portfolio-sharpe-ratio/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/portfolioOptimizer/actions/portfolio-sharpe-ratio/run', {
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
      "portfolios": [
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
| `portfolios` | array<object> | Portfolios with computed Sharpe ratios. |

## Native endpoint

Through the native Portfolio Optimizer API, this operation is `POST /v1/portfolios/analysis/mean-variance/sharpe-ratio` (base URL `https://api.portfoliooptimizer.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/portfolio-sharpe-ratio.md) for the provider-specific parameters and requirements.

