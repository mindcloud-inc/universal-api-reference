# OneMap SG: Get Nearest MRT Stops

Retrieves nearest MRT stops from OneMap SG.

```
POST https://connect.mindcloud.co/v2/universal/apps/oneMapSG/actions/get-nearest-mrt-stops/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OneMap SG `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneMapSG/actions/get-nearest-mrt-stops/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "latitude": "1.4044693603639506",
    "longitude": "103.90083627504391"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oneMapSG/actions/get-nearest-mrt-stops/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "latitude": "1.4044693603639506",
      "longitude": "103.90083627504391"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `latitude` | number | yes | The latitude to search nearby MRT stops around. Example: `1.4044693603639506`. |
| `longitude` | number | yes | The longitude to search nearby MRT stops around. Example: `103.90083627504391`. |
| `radiusInMeters` | number | no | The search radius in meters. Default: `1000`. Example: `1000`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "lat": 1,
      "lon": 1,
      "name": "Ava Chen",
      "road": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | The stop identifier. |
| `lat` | number | The stop latitude. |
| `lon` | number | The stop longitude. |
| `name` | string | The stop name. |
| `road` | string | The nearby road name. |

## Native endpoint

Through the native OneMap SG API, this operation is `GET /api/public/nearbysvc/getNearestMrtStops` (base URL `https://www.onemap.gov.sg`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-nearest-mrt-stops.md) for the provider-specific parameters and requirements.

