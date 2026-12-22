# Cloudmersive Currency: Convert Currency

Converts a currency amount in Cloudmersive Currency.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudmersiveCurrency/actions/convert-currency/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloudmersive Currency `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudmersiveCurrency/actions/convert-currency/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "source": "string",
    "destination": "string",
    "price": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudmersiveCurrency/actions/convert-currency/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "source": "string",
      "destination": "string",
      "price": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `source` | string | yes | Source currency three-digit ISO 4217 code, such as USD or EUR. |
| `destination` | string | yes | Destination currency three-digit ISO 4217 code, such as USD or EUR. |
| `price` | number | yes | Input price in the source currency, such as 19.99. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ConvertedPrice": 1,
      "CurrencySymbol": "string",
      "FormattedPriceAsString": "string",
      "ISOCurrencyCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ConvertedPrice` | number | Converted price in the destination currency. |
| `CurrencySymbol` | string | Destination currency symbol. |
| `FormattedPriceAsString` | string | Formatted destination price string. |
| `ISOCurrencyCode` | string | ISO 4217 destination currency code. |

## Native endpoint

Through the native Cloudmersive Currency API, this operation is `POST /currency/exchange-rates/convert/:source/to/:destination` (base URL `https://api.cloudmersive.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/convert-currency.md) for the provider-specific parameters and requirements.

