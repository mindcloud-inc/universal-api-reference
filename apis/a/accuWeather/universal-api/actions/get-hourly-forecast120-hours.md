# AccuWeather: Get Hourly Forecast 120 Hours

Retrieves a 120-hour hourly forecast from AccuWeather.

```
POST https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/get-hourly-forecast120-hours/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AccuWeather `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/get-hourly-forecast120-hours/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "locationKey": "349727"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/get-hourly-forecast120-hours/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "locationKey": "349727"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `locationKey` | string | yes | Required AccuWeather location key. Default: `349727`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "DateTime": "string",
      "IconPhrase": "string",
      "IsDaylight": true,
      "Temperature": {
        "Value": 1
      },
      "WeatherIcon": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `DateTime` | string |  |
| `IconPhrase` | string |  |
| `IsDaylight` | boolean |  |
| `Temperature.Value` | number |  |
| `WeatherIcon` | number |  |

## Native endpoint

Through the native AccuWeather API, this operation is `GET /forecasts/v1/hourly/120hour/:locationKey` (base URL `https://dataservice.accuweather.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-hourly-forecast120-hours.md) for the provider-specific parameters and requirements.

