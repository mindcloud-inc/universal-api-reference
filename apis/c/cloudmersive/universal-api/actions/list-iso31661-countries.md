# Cloudmersive: List ISO 3166-1 Countries

Retrieves ISO 3166-1 countries from Cloudmersive.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudmersive/actions/list-iso31661-countries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloudmersive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudmersive/actions/list-iso31661-countries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudmersive/actions/list-iso31661-countries/run', {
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
      "countries": [
        {
          "countryName": "Ava Chen",
          "currencyEnglishName": "Ava Chen",
          "isoCurrencyCode": "string",
          "isoTwoLetterCode": "string",
          "region": "string",
          "subregion": "string",
          "threeLetterCode": "string"
        }
      ],
      "successful": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `countries` | array<object> |  |
| `countries[].countryName` | string |  |
| `countries[].currencyEnglishName` | string |  |
| `countries[].isoCurrencyCode` | string |  |
| `countries[].isoTwoLetterCode` | string |  |
| `countries[].region` | string |  |
| `countries[].subregion` | string |  |
| `countries[].threeLetterCode` | string |  |
| `successful` | boolean |  |

## Native endpoint

Through the native Cloudmersive API, this operation is `POST /validate/address/country/list` (base URL `https://api.cloudmersive.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-iso31661-countries.md) for the provider-specific parameters and requirements.

