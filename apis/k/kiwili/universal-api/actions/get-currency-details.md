# Kiwili: Get Currency Details

Retrieves details for a currency in Kiwili.

```
POST https://connect.mindcloud.co/v2/universal/apps/kiwili/actions/get-currency-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kiwili `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiwili/actions/get-currency-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "currency_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiwili/actions/get-currency-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "currency_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `currency_id` | string | yes | The Kiwili currency ID. Use the string 0 for the default record when needed. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "CountryCode": "string",
      "CountryName": "Ava Chen",
      "CurrencyCode": "string",
      "CurrencyName": "Ava Chen",
      "CurrencySymbol": "string",
      "CurrencySymbolHex": "string",
      "Id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `CountryCode` | string |  |
| `CountryName` | string |  |
| `CurrencyCode` | string |  |
| `CurrencyName` | string |  |
| `CurrencySymbol` | string |  |
| `CurrencySymbolHex` | string |  |
| `Id` | number |  |

## Native endpoint

Through the native Kiwili API, this operation is `GET /currency/:currency_id` (base URL `https://mindcloud.kiwili.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-currency-details.md) for the provider-specific parameters and requirements.

