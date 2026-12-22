# GraphHopper: Compute Isochrone

Computes an isochrone map in GraphHopper.

```
POST https://connect.mindcloud.co/v2/universal/apps/graphHopper/actions/compute-isochrone/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GraphHopper `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/graphHopper/actions/compute-isochrone/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "point": "string",
    "profile": "car"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/graphHopper/actions/compute-isochrone/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "point": "string",
      "profile": "car"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `point` | string | yes | Center point as `lat,lon`. |
| `profile` | string | yes | Routing profile such as `car`, `bike`, or `foot`. Default: `car`. |
| `timeLimit` | number | no | Travel time limit in seconds. |
| `distanceLimit` | number | no | Travel distance limit in meters. |
| `buckets` | number | no | Number of isochrone buckets. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "polygons": [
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
| `polygons` | array<object> | Isochrone polygons. |

## Native endpoint

Through the native GraphHopper API, this operation is `GET /isochrone` (base URL `https://graphhopper.com/api/1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/compute-isochrone.md) for the provider-specific parameters and requirements.

