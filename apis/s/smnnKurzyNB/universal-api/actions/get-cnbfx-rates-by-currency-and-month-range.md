# Směnné kurzy ČNB: Get CNB FX Rates by Currency and Month Range

Retrieves daily FX rates for a currency and month range from Směnné kurzy ČNB.

```
POST https://connect.mindcloud.co/v2/universal/apps/smnnKurzyNB/actions/get-cnbfx-rates-by-currency-and-month-range/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Směnné kurzy ČNB `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smnnKurzyNB/actions/get-cnbfx-rates-by-currency-and-month-range/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "currency": "USD"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smnnKurzyNB/actions/get-cnbfx-rates-by-currency-and-month-range/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "currency": "USD"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `currency` | string | yes | Example: `USD`. |
| `lang` | string | no | One of: `CZ`, `EN`. Default: `CZ`. Example: `CZ`. |
| `yearMonthFrom` | string | no | Example: `2026-04`. |
| `yearMonthTo` | string | no | Example: `2026-04`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "rates": [
        {
          "amount": 1,
          "country": "string",
          "currency": "string",
          "currencyCode": "string",
          "order": 1,
          "rate": 1,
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
| `rates[].amount` | number |  |
| `rates[].country` | string |  |
| `rates[].currency` | string |  |
| `rates[].currencyCode` | string |  |
| `rates[].order` | number |  |
| `rates[].rate` | number |  |
| `rates[].validFor` | string |  |

## Native endpoint

Through the native Směnné kurzy ČNB API, this operation is `GET /fxrates/daily-range-currency` (base URL `https://api.cnb.cz/cnbapi`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-cnbfx-rates-by-currency-and-month-range.md) for the provider-specific parameters and requirements.

