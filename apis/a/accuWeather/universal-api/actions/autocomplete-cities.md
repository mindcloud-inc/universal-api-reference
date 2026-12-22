# AccuWeather: Autocomplete Cities

Finds cities in AccuWeather by autocomplete text.

```
POST https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/autocomplete-cities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AccuWeather `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/autocomplete-cities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "San"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/autocomplete-cities/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "q": "San"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `q` | string | yes | Required autocomplete query text. Default: `San`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "AdministrativeArea": {
        "LocalizedName": "Ava Chen"
      },
      "Country": {
        "LocalizedName": "Ava Chen"
      },
      "Key": "string",
      "LocalizedName": "Ava Chen",
      "Version": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `AdministrativeArea.LocalizedName` | string |  |
| `Country.LocalizedName` | string |  |
| `Key` | string |  |
| `LocalizedName` | string |  |
| `Version` | number |  |

## Native endpoint

Through the native AccuWeather API, this operation is `GET /locations/v1/cities/autocomplete` (base URL `https://dataservice.accuweather.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/autocomplete-cities.md) for the provider-specific parameters and requirements.

