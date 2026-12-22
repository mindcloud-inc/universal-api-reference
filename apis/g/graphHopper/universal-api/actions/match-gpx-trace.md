# GraphHopper: Match GPX Trace

Matches a GPX trace in GraphHopper.

```
POST https://connect.mindcloud.co/v2/universal/apps/graphHopper/actions/match-gpx-trace/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GraphHopper `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/graphHopper/actions/match-gpx-trace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "gpx": "string",
    "profile": "car"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/graphHopper/actions/match-gpx-trace/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "gpx": "string",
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
| `gpx` | string | yes | GPX XML content to map-match. |
| `profile` | string | yes | Routing profile for map matching. Default: `car`. |
| `gpsAccuracy` | number | no | GPS accuracy in meters. |
| `locale` | string | no | Locale of instructions. Default: `en`. |
| `instructions` | boolean | no | Whether turn-by-turn instructions should be calculated. |
| `pointsEncoded` | boolean | no | Whether returned geometry should use encoded polyline format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "info": {},
      "paths": [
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
| `info` | object | Response metadata. |
| `paths` | array<object> | Matched route paths. |

## Native endpoint

Through the native GraphHopper API, this operation is `POST /match` (base URL `https://graphhopper.com/api/1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/match-gpx-trace.md) for the provider-specific parameters and requirements.

