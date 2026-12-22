# Finnish Railway Traffic: List stations

Retrieves stations from Finnish Railway Traffic.

```
POST https://connect.mindcloud.co/v2/universal/apps/finnishRailwayTraffic/actions/list-stations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Finnish Railway Traffic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/finnishRailwayTraffic/actions/list-stations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/finnishRailwayTraffic/actions/list-stations/run', {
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
      "latitude": 1,
      "longitude": 1,
      "passengerTraffic": true,
      "stationName": "Ava Chen",
      "stationShortCode": "string",
      "stationType": "string",
      "stationUICCode": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `countryCode` | string |  |
| `latitude` | number |  |
| `longitude` | number |  |
| `passengerTraffic` | boolean |  |
| `stationName` | string |  |
| `stationShortCode` | string |  |
| `stationType` | string |  |
| `stationUICCode` | number |  |

## Native endpoint

Through the native Finnish Railway Traffic API, this operation is `GET /api/v1/metadata/stations` (base URL `https://rata.digitraffic.fi`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-stations.md) for the provider-specific parameters and requirements.

