# Open-Elevation: Look Up Elevation

Retrieves elevations from Open-Elevation for coordinates in the query string.

```
POST https://connect.mindcloud.co/v2/universal/apps/openElevation/actions/look-up-elevation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Open-Elevation `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openElevation/actions/look-up-elevation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "locations": "41.161758,-8.583933"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openElevation/actions/look-up-elevation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "locations": "41.161758,-8.583933"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `locations` | string | yes | Latitude,longitude pairs separated by \|, for example 41.161758,-8.583933 or 10,10\|20,20. Example: `41.161758,-8.583933`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "elevation": 1,
      "latitude": 1,
      "longitude": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `elevation` | number | Elevation in meters. |
| `latitude` | number | Latitude of the requested coordinate. |
| `longitude` | number | Longitude of the requested coordinate. |

## Native endpoint

Through the native Open-Elevation API, this operation is `GET /api/v1/lookup` (base URL `https://api.open-elevation.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/look-up-elevation.md) for the provider-specific parameters and requirements.

