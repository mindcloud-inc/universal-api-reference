# Cloudmersive: List Available Currencies

Retrieves available currencies and countries from Cloudmersive.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudmersive/actions/list-available-currencies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloudmersive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudmersive/actions/list-available-currencies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudmersive/actions/list-available-currencies/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "currencies": [
        {
          "countryIsoTwoLetterCode": "string",
          "countryName": "Ava Chen",
          "countryThreeLetterCode": "string",
          "currencyEnglishName": "Ava Chen",
          "currencySymbol": "string",
          "isEuropeanUnionMember": true,
          "isoCurrencyCode": "string"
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
| `currencies` | array<object> |  |
| `currencies[].countryIsoTwoLetterCode` | string |  |
| `currencies[].countryName` | string |  |
| `currencies[].countryThreeLetterCode` | string |  |
| `currencies[].currencyEnglishName` | string |  |
| `currencies[].currencySymbol` | string |  |
| `currencies[].isEuropeanUnionMember` | boolean |  |
| `currencies[].isoCurrencyCode` | string |  |

## Native endpoint

Through the native Cloudmersive API, this operation is `POST /currency/exchange-rates/list-available` (base URL `https://api.cloudmersive.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-available-currencies.md) for the provider-specific parameters and requirements.

