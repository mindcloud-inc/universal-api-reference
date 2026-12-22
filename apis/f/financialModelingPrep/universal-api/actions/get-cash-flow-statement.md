# Financial Modeling Prep: Get Cash Flow Statement

Retrieves cash flow statements from Financial Modeling Prep.

```
POST https://connect.mindcloud.co/v2/universal/apps/financialModelingPrep/actions/get-cash-flow-statement/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Financial Modeling Prep `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/financialModelingPrep/actions/get-cash-flow-statement/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/financialModelingPrep/actions/get-cash-flow-statement/run', {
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
      "capitalExpenditure": 1,
      "date": "2026-05-07T12:00:00.000Z",
      "fiscalYear": "string",
      "freeCashFlow": 1,
      "netIncome": 1,
      "operatingCashFlow": 1,
      "period": "string",
      "reportedCurrency": "string",
      "symbol": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `capitalExpenditure` | number |  |
| `date` | date |  |
| `fiscalYear` | string |  |
| `freeCashFlow` | number |  |
| `netIncome` | number |  |
| `operatingCashFlow` | number |  |
| `period` | string |  |
| `reportedCurrency` | string |  |
| `symbol` | string |  |

## Native endpoint

Through the native Financial Modeling Prep API, this operation is `GET /cash-flow-statement` (base URL `https://financialmodelingprep.com/stable`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-cash-flow-statement.md) for the provider-specific parameters and requirements.

