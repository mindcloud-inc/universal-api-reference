# Exchange Rates API: Convert Currency

Converts an amount between currencies in Exchange Rates API.

```
POST https://connect.mindcloud.co/v2/universal/apps/exchangeRatesAPI/actions/convert-currency/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Exchange Rates API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/exchangeRatesAPI/actions/convert-currency/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "from": "USD",
    "to": "EUR",
    "amount": "25"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/exchangeRatesAPI/actions/convert-currency/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "from": "USD",
      "to": "EUR",
      "amount": "25"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | string | yes | Three-letter currency code to convert from. Example: `USD`. |
| `to` | string | yes | Three-letter currency code to convert to. Example: `EUR`. |
| `amount` | number | yes | Amount to convert. Example: `25`. |
| `date` | date | no | Optional historical conversion date in YYYY-MM-DD format. Example: `2024-01-15`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "date": "2026-05-07T12:00:00.000Z",
      "historical": true,
      "info": {},
      "query": {},
      "result": 1,
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `date` | date | Date for the conversion rate data. |
| `historical` | boolean | Whether historical rates were used for this conversion. |
| `info` | object | Conversion rate metadata including timestamp and rate. |
| `query` | object | Conversion query details including from currency, to currency, and amount. |
| `result` | number | Converted amount result. |
| `success` | boolean | Whether the conversion request succeeded. |

## Native endpoint

Through the native Exchange Rates API API, this operation is `GET convert` (base URL `https://api.exchangeratesapi.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/convert-currency.md) for the provider-specific parameters and requirements.

