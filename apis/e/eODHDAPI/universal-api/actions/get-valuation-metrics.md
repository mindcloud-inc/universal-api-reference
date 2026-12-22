# EODHD: Get Valuation Metrics

Retrieves valuation metrics for a symbol from EODHD API.

```
POST https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/get-valuation-metrics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EODHD `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/get-valuation-metrics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "symbol": "AAPL.US"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/get-valuation-metrics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "symbol": "AAPL.US"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `symbol` | string | yes | EODHD ticker in `{symbol}.{exchange}` format, such as `AAPL.US`. Example: `AAPL.US`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "EnterpriseValue": 1,
      "EnterpriseValueEbitda": 1,
      "EnterpriseValueRevenue": 1,
      "ForwardPE": 1,
      "PriceBookMRQ": 1,
      "PriceSalesTTM": 1,
      "TrailingPE": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `EnterpriseValue` | number | Enterprise value. |
| `EnterpriseValueEbitda` | number | Enterprise value to EBITDA. |
| `EnterpriseValueRevenue` | number | Enterprise value to revenue. |
| `ForwardPE` | number | Forward PE ratio. |
| `PriceBookMRQ` | number | Price-to-book ratio. |
| `PriceSalesTTM` | number | Price-to-sales ratio. |
| `TrailingPE` | number | Trailing PE ratio. |

## Native endpoint

Through the native EODHD API, this operation is `GET /fundamentals/{symbol}` (base URL `https://eodhd.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-valuation-metrics.md) for the provider-specific parameters and requirements.

