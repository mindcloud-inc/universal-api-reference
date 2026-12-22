# Finnhub: List Dividends

Retrieves dividends from Finnhub.

```
POST https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/list-dividends/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Finnhub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/list-dividends/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "symbol": "e.g. AAPL",
    "from": "2025-01-01",
    "to": "2025-12-31"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/list-dividends/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "symbol": "e.g. AAPL",
      "from": "2025-01-01",
      "to": "2025-12-31"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `symbol` | string | yes | Company symbol, such as AAPL. Example: `e.g. AAPL`. |
| `from` | string | yes | Start date in YYYY-MM-DD format. Example: `2025-01-01`. |
| `to` | string | yes | End date in YYYY-MM-DD format. Example: `2025-12-31`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "adjustedAmount": 1,
      "amount": 1,
      "currency": "string",
      "date": "2026-05-07T12:00:00.000Z",
      "declarationDate": "2026-05-07T12:00:00.000Z",
      "frequency": "string",
      "payDate": "2026-05-07T12:00:00.000Z",
      "recordDate": "2026-05-07T12:00:00.000Z",
      "symbol": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `adjustedAmount` | number |  |
| `amount` | number |  |
| `currency` | string |  |
| `date` | date |  |
| `declarationDate` | date |  |
| `frequency` | string |  |
| `payDate` | date |  |
| `recordDate` | date |  |
| `symbol` | string |  |

## Native endpoint

Through the native Finnhub API, this operation is `GET /stock/dividend` (base URL `https://finnhub.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-dividends.md) for the provider-specific parameters and requirements.

