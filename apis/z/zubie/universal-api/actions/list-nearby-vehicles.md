# Zubie: List Nearby Vehicles

Retrieves nearby vehicles from Zubie.

```
POST https://connect.mindcloud.co/v2/universal/apps/zubie/actions/list-nearby-vehicles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zubie `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zubie/actions/list-nearby-vehicles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "lat": "string",
    "lot": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zubie/actions/list-nearby-vehicles/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "lat": "string",
      "lot": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `lat` | string | yes | Latitude of the point. |
| `lot` | string | yes | Longitude of the point. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "distance_in_miles": 1,
      "key": "string",
      "nickname": "Ava Chen",
      "vehicle_location": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `distance_in_miles` | number |  |
| `key` | string |  |
| `nickname` | string |  |
| `vehicle_location` | object |  |

## Native endpoint

Through the native Zubie API, this operation is `GET /vehicles/nearby` (base URL `https://api.zubiecar.com/api/v2/zinc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-nearby-vehicles.md) for the provider-specific parameters and requirements.

