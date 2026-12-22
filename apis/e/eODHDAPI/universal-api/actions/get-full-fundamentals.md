# EODHD: Get Full Fundamentals

Retrieves full fundamentals for a symbol from EODHD API.

```
POST https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/get-full-fundamentals/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EODHD `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/get-full-fundamentals/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/get-full-fundamentals/run', {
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
      "AnalystRatings": {},
      "Earnings": {},
      "ESGScores": {},
      "Financials": {},
      "General": {},
      "Highlights": {},
      "Holders": {},
      "InsiderTransactions": {},
      "SharesStats": {},
      "SplitsDividends": {},
      "Technicals": {},
      "Valuation": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `AnalystRatings` | object | Analyst rating summary. |
| `Earnings` | object | Earnings data. |
| `ESGScores` | object | ESG score data. |
| `Financials` | object | Financial statement data. |
| `General` | object | General company metadata. |
| `Highlights` | object | Key financial highlights. |
| `Holders` | object | Holder data. |
| `InsiderTransactions` | object | Insider transaction data. |
| `SharesStats` | object | Share statistics. |
| `SplitsDividends` | object | Splits and dividends summary. |
| `Technicals` | object | Technical summary. |
| `Valuation` | object | Valuation metrics. |

## Native endpoint

Through the native EODHD API, this operation is `GET /fundamentals/{symbol}` (base URL `https://eodhd.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-full-fundamentals.md) for the provider-specific parameters and requirements.

