# EODHD: Get Cash Flow Fundamentals

Retrieves cash flow fundamentals for a symbol from EODHD API.

```
POST https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/get-cash-flow-fundamentals/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EODHD `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/get-cash-flow-fundamentals/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/get-cash-flow-fundamentals/run', {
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
      "capitalExpenditures": 1,
      "changeInCash": 1,
      "currency_symbol": "string",
      "date": "2026-05-07T12:00:00.000Z",
      "filing_date": "2026-05-07T12:00:00.000Z",
      "freeCashFlow": 1,
      "totalCashFromOperatingActivities": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `capitalExpenditures` | number | Capital expenditures. |
| `changeInCash` | number | Change in cash. |
| `currency_symbol` | string | Statement currency. |
| `date` | date | Statement date. |
| `filing_date` | date | Filing date. |
| `freeCashFlow` | number | Free cash flow when returned. |
| `totalCashFromOperatingActivities` | number | Operating cash flow. |

## Native endpoint

Through the native EODHD API, this operation is `GET /fundamentals/{symbol}` (base URL `https://eodhd.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-cash-flow-fundamentals.md) for the provider-specific parameters and requirements.

