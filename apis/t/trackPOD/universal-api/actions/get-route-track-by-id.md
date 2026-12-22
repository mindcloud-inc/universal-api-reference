# Track-POD: Get Route Track By Id

Retrieves route tracking details from Track-POD by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/trackPOD/actions/get-route-track-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Track-POD `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trackPOD/actions/get-route-track-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "route-1001"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trackPOD/actions/get-route-track-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "route-1001"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Track-POD unique identifier for the route track. Example: `route-1001`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "TrackPoints": [
        {
          "Date": "2026-05-07T12:00:00.000Z",
          "Lat": 1,
          "Lng": 1,
          "Speed": 1
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `TrackPoints` | array<object> | List of track points |
| `TrackPoints[].Date` | date | Date |
| `TrackPoints[].Lat` | number | Latitude |
| `TrackPoints[].Lng` | number | Longitude |
| `TrackPoints[].Speed` | number | Speed, m/s |

## Native endpoint

Through the native Track-POD API, this operation is `GET /Route/Track/Id/:id` (base URL `https://api.track-pod.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-route-track-by-id.md) for the provider-specific parameters and requirements.

