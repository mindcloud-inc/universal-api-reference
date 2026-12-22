# Becon: Get Currency Rate

Retrieves a cryptocurrency-to-fiat exchange rate from Becon.

```
POST https://connect.mindcloud.co/v2/universal/apps/becon/actions/get-currency-rate/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Becon `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/becon/actions/get-currency-rate/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "cryptoCurrencyName": "Ava Chen",
    "currency": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/becon/actions/get-currency-rate/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "cryptoCurrencyName": "Ava Chen",
      "currency": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cryptoCurrencyName` | string | yes | Crypto currency ISO name, for example btc or bnb. |
| `currency` | string | yes | Target fiat currency ISO name, for example eur or usd. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "price": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `price` | string | Exchange rate value for the requested crypto and fiat pair. |

## Native endpoint

Through the native Becon API, this operation is `GET /v1/currencies/:cryptoCurrencyName` (base URL `https://external-api.bcon.global/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-currency-rate.md) for the provider-specific parameters and requirements.

