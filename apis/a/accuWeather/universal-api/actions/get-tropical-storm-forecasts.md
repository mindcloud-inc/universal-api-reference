# AccuWeather: Get Tropical Storm Forecasts

Retrieves tropical storm forecasts from AccuWeather by year, basin, and government ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/get-tropical-storm-forecasts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AccuWeather `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/get-tropical-storm-forecasts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "basin": "AL",
    "govId": "2",
    "year": "2024"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/accuWeather/actions/get-tropical-storm-forecasts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "basin": "AL",
      "govId": "2",
      "year": "2024"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `basin` | string | yes | Required tropical basin code. Default: `AL`. |
| `govId` | string | yes | Required government storm ID. Default: `2`. |
| `year` | string | yes | Required four-digit year. Default: `2024`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Category": "string",
      "DateTime": "string",
      "Latitude": 1,
      "Longitude": 1,
      "Text": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Category` | string |  |
| `DateTime` | string |  |
| `Latitude` | number |  |
| `Longitude` | number |  |
| `Text` | string |  |

## Native endpoint

Through the native AccuWeather API, this operation is `GET /tropical/v1/gov/storms/:year/:basin/:govId/forecasts` (base URL `https://dataservice.accuweather.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-tropical-storm-forecasts.md) for the provider-specific parameters and requirements.

