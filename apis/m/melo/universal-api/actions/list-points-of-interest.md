# Melo: List Points of Interest

Retrieves points of interest from Melo near specific coordinates.

```
POST https://connect.mindcloud.co/v2/universal/apps/melo/actions/list-points-of-interest/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Melo `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/melo/actions/list-points-of-interest/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "lat": 1,
    "lon": 1,
    "facilities": "school,kindergarten"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/melo/actions/list-points-of-interest/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "lat": 1,
      "lon": 1,
      "facilities": "school,kindergarten"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `lat` | number | yes | Latitude coordinate. |
| `lon` | number | yes | Longitude coordinate. |
| `radius` | number | no | Search radius in kilometers. Default: `3`. |
| `facilities` | string<string> | yes | Facility types to include, comma-separated (for example school,kindergarten,bus_stop). Example: `school,kindergarten`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {},
      "lat": 1,
      "lon": 1,
      "name": "Ava Chen",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes` | object |  |
| `lat` | number |  |
| `lon` | number |  |
| `name` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Melo API, this operation is `GET /indicators/points_of_interest` (base URL `https://preprod-api.notif.immo`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-points-of-interest.md) for the provider-specific parameters and requirements.

