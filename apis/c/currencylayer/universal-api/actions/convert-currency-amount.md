# Currencylayer: Convert Currency Amount

Converts a currency amount using Currencylayer rates.

```
POST https://connect.mindcloud.co/v2/universal/apps/currencylayer/actions/convert-currency-amount/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Currencylayer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/currencylayer/actions/convert-currency-amount/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fromCurrency": "string",
    "toCurrency": "string",
    "amount": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/currencylayer/actions/convert-currency-amount/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fromCurrency": "string",
      "toCurrency": "string",
      "amount": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fromCurrency` | string | yes | 3-letter currency code to convert from. |
| `toCurrency` | string | yes | 3-letter currency code to convert to. |
| `amount` | number | yes | Amount to convert. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Currencylayer API returns.

## Native endpoint

Through the native Currencylayer API, this operation is `GET /convert` (base URL `https://api.currencylayer.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/convert-currency-amount.md) for the provider-specific parameters and requirements.

