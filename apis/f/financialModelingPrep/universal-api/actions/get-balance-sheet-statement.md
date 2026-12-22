# Financial Modeling Prep: Get Balance Sheet Statement

Retrieves balance sheet statements from Financial Modeling Prep.

```
POST https://connect.mindcloud.co/v2/universal/apps/financialModelingPrep/actions/get-balance-sheet-statement/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Financial Modeling Prep `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/financialModelingPrep/actions/get-balance-sheet-statement/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "symbol": "AAPL"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/financialModelingPrep/actions/get-balance-sheet-statement/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "symbol": "AAPL"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `symbol` | string | yes | Stock ticker symbol, such as AAPL. Example: `AAPL`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cashAndCashEquivalents": 1,
      "date": "2026-05-07T12:00:00.000Z",
      "fiscalYear": "string",
      "period": "string",
      "reportedCurrency": "string",
      "symbol": "string",
      "totalAssets": 1,
      "totalDebt": 1,
      "totalEquity": 1,
      "totalLiabilities": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cashAndCashEquivalents` | number |  |
| `date` | date |  |
| `fiscalYear` | string |  |
| `period` | string |  |
| `reportedCurrency` | string |  |
| `symbol` | string |  |
| `totalAssets` | number |  |
| `totalDebt` | number |  |
| `totalEquity` | number |  |
| `totalLiabilities` | number |  |

## Native endpoint

Through the native Financial Modeling Prep API, this operation is `GET /balance-sheet-statement` (base URL `https://financialmodelingprep.com/stable`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-balance-sheet-statement.md) for the provider-specific parameters and requirements.

