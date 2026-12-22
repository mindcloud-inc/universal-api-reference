# AccuWeather: Get MinuteCast By Geoposition

Retrieves MinuteCast data from AccuWeather by geoposition.

```
POST https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/get-minute-cast-by-geoposition/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AccuWeather `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/get-minute-cast-by-geoposition/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "40.779,-73.969"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/get-minute-cast-by-geoposition/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "q": "40.779,-73.969"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `q` | string | yes | Required geoposition as latitude,longitude. Default: `40.779,-73.969`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Link": "https://example.com",
      "Minutes": [
        {}
      ],
      "MobileLink": "https://example.com",
      "Summary": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Link` | string |  |
| `Minutes` | array<object> |  |
| `MobileLink` | string |  |
| `Summary` | string |  |

## Native endpoint

Through the native AccuWeather API, this operation is `GET /forecasts/v1/minute` (base URL `https://dataservice.accuweather.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-minute-cast-by-geoposition.md) for the provider-specific parameters and requirements.

