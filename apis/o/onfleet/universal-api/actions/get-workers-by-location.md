# Onfleet: Get Workers By Location

Finds workers in Onfleet near a location.

```
POST https://connect.mindcloud.co/v2/universal/apps/onfleet/actions/get-workers-by-location/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Onfleet `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/onfleet/actions/get-workers-by-location/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "longitude": 1,
    "latitude": 1,
    "radius": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/onfleet/actions/get-workers-by-location/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "longitude": 1,
      "latitude": 1,
      "radius": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `longitude` | number | yes | The longitude component of the coordinate pair. |
| `latitude` | number | yes | The latitude component of the coordinate pair. |
| `radius` | number | yes | The radius around the coordinate pair to search within. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "workers": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `workers` | array |  |

## Native endpoint

Through the native Onfleet API, this operation is `GET /workers/location` (base URL `https://onfleet.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-workers-by-location.md) for the provider-specific parameters and requirements.

