# Směnné kurzy ČNB: Get CNB Forward Daily by Currency Pair, Date Range, and Maturity

Retrieves forward rates by currency pair, date range, and maturity from Směnné kurzy ČNB.

```
POST https://connect.mindcloud.co/v2/universal/apps/smnnKurzyNB/actions/get-cnb-forward-daily-by-currency-pair-date-range-and-maturity/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Směnné kurzy ČNB `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smnnKurzyNB/actions/get-cnb-forward-daily-by-currency-pair-date-range-and-maturity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "currencyPair": "USD_TO_CZK",
    "dateFrom": "2026-04-01",
    "maturity": "THREE_MONTH"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smnnKurzyNB/actions/get-cnb-forward-daily-by-currency-pair-date-range-and-maturity/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "currencyPair": "USD_TO_CZK",
      "dateFrom": "2026-04-01",
      "maturity": "THREE_MONTH"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `currencyPair` | string | yes | One of: `ALL`, `EUR_TO_CZK`, `USD_TO_CZK`. Example: `USD_TO_CZK`. |
| `dateFrom` | date | yes | Example: `2026-04-01`. |
| `dateTo` | date | no | Example: `2026-04-30`. |
| `maturity` | string | yes | One of: `ALL`, `SIX_MONTH`, `THREE_MONTH`. Example: `THREE_MONTH`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "forwardPoints": [
        {
          "ccyPair": "string",
          "forwardPoints": 1,
          "maturity": "string",
          "validFor": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `forwardPoints[].ccyPair` | string |  |
| `forwardPoints[].forwardPoints` | number |  |
| `forwardPoints[].maturity` | string |  |
| `forwardPoints[].validFor` | string |  |

## Native endpoint

Through the native Směnné kurzy ČNB API, this operation is `GET /forward/daily-range-currency-pair-maturity` (base URL `https://api.cnb.cz/cnbapi`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-cnb-forward-daily-by-currency-pair-date-range-and-maturity.md) for the provider-specific parameters and requirements.

