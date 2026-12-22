# Golemio API: List Air Quality Station History

Finds air quality station history in the Golemio API.

```
POST https://connect.mindcloud.co/v2/universal/apps/golemioAPI/actions/list-air-quality-station-history/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Golemio API `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/golemioAPI/actions/list-air-quality-station-history/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/golemioAPI/actions/list-air-quality-station-history/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "id": "string",
      "measurement": {
        "AQHourlyIndex": "https://example.com",
        "components": {
          "averagedTime": {
            "averagedHours": "string",
            "value": 1
          },
          "type": "string"
        }
      },
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Air-quality station identifier. |
| `measurement` | object | Air-quality measurement payload. |
| `measurement.AQHourlyIndex` | string | Hourly air-quality index. |
| `measurement.components` | array<object> | Measured pollutant components. |
| `measurement.components.averagedTime` | object | Averaging window and value. |
| `measurement.components.averagedTime.averagedHours` | string | Averaging window in hours. |
| `measurement.components.averagedTime.value` | number | Measured averaged value. |
| `measurement.components.type` | string | Component pollutant type. |
| `updatedAt` | date | Measurement update time when returned by Golemio. |

## Native endpoint

Through the native Golemio API API, this operation is `GET /v2/airqualitystations/history` (base URL `https://api.golemio.cz`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-air-quality-station-history.md) for the provider-specific parameters and requirements.

