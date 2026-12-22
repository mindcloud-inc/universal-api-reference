# Geocodio: Calculate Distance From Origin

Retrieves distances from one origin in Geocodio.

```
POST https://connect.mindcloud.co/v2/universal/apps/geocodio/actions/calculate-distance-from-origin/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Geocodio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/geocodio/actions/calculate-distance-from-origin/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "origin": "38.8977,-77.0365,WhiteHouse",
    "destinations[]": "38.8895,-77.0353,WashingtonMonument"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/geocodio/actions/calculate-distance-from-origin/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "origin": "38.8977,-77.0365,WhiteHouse",
      "destinations[]": "38.8895,-77.0353,WashingtonMonument"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `origin` | string | yes | Origin coordinate or address. Example: `38.8977,-77.0365,WhiteHouse`. |
| `destinations[]` | array<string> | yes | Destination coordinates or addresses. Example: `38.8895,-77.0353,WashingtonMonument`. |
| `mode` | string | no | Distance calculation mode: driving or straightline. One of: `0`, `1`. Default: `straightline`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `units` | string | no | Distance units: miles or km. One of: `0`, `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "destinations": [
        {
          "distanceKm": 1,
          "distanceMiles": 1,
          "durationSeconds": 1,
          "id": "string",
          "location": [
            1
          ],
          "query": "string"
        }
      ],
      "mode": "string",
      "origin": {
        "id": "string",
        "location": [
          1
        ],
        "query": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `destinations` | array<object> | Calculated destination distances. |
| `destinations[].distanceKm` | number | Distance in kilometers. |
| `destinations[].distanceMiles` | number | Distance in miles. |
| `destinations[].durationSeconds` | number | Travel duration in seconds for driving mode. |
| `destinations[].id` | string | Destination identifier when provided. |
| `destinations[].location` | array<number> | Destination coordinates as latitude and longitude. |
| `destinations[].query` | string | Original destination query. |
| `mode` | string | Distance calculation mode. |
| `origin` | object | Origin location metadata. |
| `origin.id` | string | Origin identifier when provided. |
| `origin.location` | array<number> | Origin coordinates as latitude and longitude. |
| `origin.query` | string | Original origin query. |

## Native endpoint

Through the native Geocodio API, this operation is `GET /distance` (base URL `https://api.geocod.io/v1.12`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/calculate-distance-from-origin.md) for the provider-specific parameters and requirements.

