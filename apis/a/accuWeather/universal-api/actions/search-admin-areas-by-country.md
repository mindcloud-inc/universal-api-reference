# AccuWeather: Search Admin Areas By Country

Finds admin areas in AccuWeather by country.

```
POST https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/search-admin-areas-by-country/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AccuWeather `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/search-admin-areas-by-country/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "countryCode": "US",
    "q": "New"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/search-admin-areas-by-country/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "countryCode": "US",
      "q": "New"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `countryCode` | string | yes | Required AccuWeather country code. Default: `US`. |
| `q` | string | yes | Required search query text. Default: `New`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "EnglishName": "Ava Chen",
      "EnglishType": "string",
      "ID": "string",
      "LocalizedName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `EnglishName` | string |  |
| `EnglishType` | string |  |
| `ID` | string |  |
| `LocalizedName` | string |  |

## Native endpoint

Through the native AccuWeather API, this operation is `GET /locations/v1/adminareas/:countryCode/search` (base URL `https://dataservice.accuweather.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-admin-areas-by-country.md) for the provider-specific parameters and requirements.

