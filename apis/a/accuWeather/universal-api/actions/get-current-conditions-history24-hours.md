# AccuWeather: Get Current Conditions History 24 Hours

Retrieves 24-hour current conditions history from AccuWeather.

```
POST https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/get-current-conditions-history24-hours/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AccuWeather `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/get-current-conditions-history24-hours/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/get-current-conditions-history24-hours/run', {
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
      "IsDayTime": true,
      "LocalObservationDateTime": "string",
      "Temperature": {
        "Metric": {
          "Value": 1
        }
      },
      "WeatherIcon": 1,
      "WeatherText": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `IsDayTime` | boolean |  |
| `LocalObservationDateTime` | string |  |
| `Temperature.Metric.Value` | number |  |
| `WeatherIcon` | number |  |
| `WeatherText` | string |  |

## Native endpoint

Through the native AccuWeather API, this operation is `GET /currentconditions/v1/:locationKey/historical/24` (base URL `https://dataservice.accuweather.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-conditions-history24-hours.md) for the provider-specific parameters and requirements.

