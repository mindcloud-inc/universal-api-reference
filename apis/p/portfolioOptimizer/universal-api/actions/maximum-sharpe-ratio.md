# Portfolio Optimizer: Maximum Sharpe Ratio



```
POST https://connect.mindcloud.co/v2/universal/apps/portfolioOptimizer/actions/maximum-sharpe-ratio/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Portfolio Optimizer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/portfolioOptimizer/actions/maximum-sharpe-ratio/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "mu[]": [
      1
    ],
    "r_f": 1,
    "Sigma[]": [
      [
        "string"
      ]
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/portfolioOptimizer/actions/maximum-sharpe-ratio/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "mu[]": [1],
      "r_f": 1,
      "Sigma[]": [["string"]]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `mu[]` | array<number> | yes | Required asset arithmetic returns vector. |
| `r_f` | number | yes | Required risk-free rate. |
| `Sigma[]` | array<array> | yes | Required asset covariance matrix. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `G[]` | array<array> | no | Optional matrix defining asset groups. |
| `l[]` | array<number> | no | Optional minimum weights for each asset. |
| `u[]` | array<number> | no | Optional maximum weights for each asset. |
| `uG[]` | array<number> | no | Optional maximum weights for the defined asset groups. |
| `wMax` | number | no | Optional upper bound on total portfolio exposure. |
| `wMin` | number | no | Optional lower bound on total portfolio exposure. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assetsWeights": [
        1
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assetsWeights` | array<number> | Optimal asset weights for the maximum Sharpe ratio portfolio. |

## Native endpoint

Through the native Portfolio Optimizer API, this operation is `POST /v1/portfolio/optimization/maximum-sharpe-ratio` (base URL `https://api.portfoliooptimizer.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/maximum-sharpe-ratio.md) for the provider-specific parameters and requirements.

