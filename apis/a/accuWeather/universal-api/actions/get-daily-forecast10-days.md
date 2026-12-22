# AccuWeather: Get Daily Forecast 10 Days

Retrieves a 10-day daily forecast from AccuWeather.

```
POST https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/get-daily-forecast10-days/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AccuWeather `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/get-daily-forecast10-days/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/get-daily-forecast10-days/run', {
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
      "DailyForecasts": {
        "Date": "string",
        "Day": {
          "IconPhrase": "string"
        },
        "Temperature": {
          "Maximum": {
            "Value": 1
          },
          "Minimum": {
            "Value": 1
          }
        }
      },
      "Headline": {
        "Text": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `DailyForecasts.Date` | string |  |
| `DailyForecasts.Day.IconPhrase` | string |  |
| `DailyForecasts.Temperature.Maximum.Value` | number |  |
| `DailyForecasts.Temperature.Minimum.Value` | number |  |
| `Headline.Text` | string |  |

## Native endpoint

Through the native AccuWeather API, this operation is `GET /forecasts/v1/daily/10day/:locationKey` (base URL `https://dataservice.accuweather.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-daily-forecast10-days.md) for the provider-specific parameters and requirements.

