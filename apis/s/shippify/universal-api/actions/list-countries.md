# Shippify: List Countries

Retrieves the list of supported countries from Shippify.

```
POST https://connect.mindcloud.co/v2/universal/apps/shippify/actions/list-countries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shippify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shippify/actions/list-countries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shippify/actions/list-countries/run', {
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
      "countryCode": "string",
      "createdAt": "string",
      "defaultCityId": 1,
      "defaultCityName": "Ava Chen",
      "id": 1,
      "isSaasVisible": 1,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `countryCode` | string | ISO-style Shippify country code. |
| `createdAt` | string | Country creation timestamp. |
| `defaultCityId` | number | Default city identifier for the country when available. |
| `defaultCityName` | string | Default city name for the country when available. |
| `id` | number | Country identifier. |
| `isSaasVisible` | number | Whether the country is visible in Shippify's SaaS experience. |
| `name` | string | Country name. |

## Native endpoint

Through the native Shippify API, this operation is `GET /v1/country` (base URL `https://api.shippify.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-countries.md) for the provider-specific parameters and requirements.

