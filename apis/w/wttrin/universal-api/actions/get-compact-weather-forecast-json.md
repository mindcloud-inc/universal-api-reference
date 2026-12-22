# wttr.in: Get Compact Weather Forecast JSON

Retrieves compact weather forecast JSON from wttr.in.

```
POST https://connect.mindcloud.co/v2/universal/apps/wttrin/actions/get-compact-weather-forecast-json/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a wttr.in `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wttrin/actions/get-compact-weather-forecast-json/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "location": "London"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wttrin/actions/get-compact-weather-forecast-json/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "location": "London"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `location` | string | yes | City, airport code, domain, postal code, GPS coordinates, or supported wttr.in location expression. Example: `London`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "current_condition": [
        {}
      ],
      "nearest_area": [
        {}
      ],
      "request": [
        {}
      ],
      "weather": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `current_condition` | array<object> | Current observed weather conditions. |
| `nearest_area` | array<object> | Resolved nearest weather area for the request. |
| `request` | array<object> | Location request metadata. |
| `weather` | array<object> | Compact forecast days without hourly data. |

## Native endpoint

Through the native wttr.in API, this operation is `GET /[:location]` (base URL `https://wttr.in`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-compact-weather-forecast-json.md) for the provider-specific parameters and requirements.

