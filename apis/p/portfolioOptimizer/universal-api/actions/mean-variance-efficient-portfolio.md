# Portfolio Optimizer: Mean-Variance Efficient Portfolio



```
POST https://connect.mindcloud.co/v2/universal/apps/portfolioOptimizer/actions/mean-variance-efficient-portfolio/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Portfolio Optimizer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/portfolioOptimizer/actions/mean-variance-efficient-portfolio/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/portfolioOptimizer/actions/mean-variance-efficient-portfolio/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `G[]` | array<array> | no | Optional matrix defining asset groups. |
| `l[]` | array<number> | no | Optional minimum weights for each asset. |
| `mvC` | number | no | Optional upper bound on portfolio volatility. |
| `rC` | number | no | Optional target portfolio return. |
| `u[]` | array<number> | no | Optional maximum weights for each asset. |
| `uG[]` | array<number> | no | Optional maximum weights for the defined asset groups. |
| `vC` | number | no | Optional target portfolio volatility. |
| `wMax` | number | no | Optional upper bound on total portfolio exposure. |
| `wMin` | number | no | Optional lower bound on total portfolio exposure. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Portfolio Optimizer API returns.

## Native endpoint

Through the native Portfolio Optimizer API, this operation is `POST /v1/portfolio/optimization/mean-variance-efficient` (base URL `https://api.portfoliooptimizer.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/mean-variance-efficient-portfolio.md) for the provider-specific parameters and requirements.

