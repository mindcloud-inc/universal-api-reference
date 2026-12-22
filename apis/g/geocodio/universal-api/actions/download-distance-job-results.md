# Geocodio: Download Distance Job Results

Retrieves completed distance job results from Geocodio.

```
POST https://connect.mindcloud.co/v2/universal/apps/geocodio/actions/download-distance-job-results/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Geocodio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/geocodio/actions/download-distance-job-results/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "identifier": "abc123xyz"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/geocodio/actions/download-distance-job-results/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "identifier": "abc123xyz"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `identifier` | string | yes | Distance job identifier. Example: `abc123xyz`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "mode": "string",
      "results": [
        {
          "destinations": [
            {
              "distanceKm": 1,
              "distanceMiles": 1,
              "durationSeconds": 1,
              "id": "string",
              "location": [
                1
              ]
            }
          ],
          "origin": {
            "id": "string",
            "location": [
              1
            ]
          }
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
| `mode` | string | Distance calculation mode. |
| `results` | array<object> | Distance matrix rows by origin. |
| `results[].destinations` | array<object> | Calculated destination distances for this origin. |
| `results[].destinations[].distanceKm` | number | Distance in kilometers. |
| `results[].destinations[].distanceMiles` | number | Distance in miles. |
| `results[].destinations[].durationSeconds` | number | Travel duration in seconds for driving mode. |
| `results[].destinations[].id` | string | Destination identifier when provided. |
| `results[].destinations[].location` | array<number> | Destination coordinates as latitude and longitude. |
| `results[].origin` | object | Origin location metadata. |
| `results[].origin.id` | string | Origin identifier when provided. |
| `results[].origin.location` | array<number> | Origin coordinates as latitude and longitude. |

## Native endpoint

Through the native Geocodio API, this operation is `GET /distance-jobs/{identifier}/download` (base URL `https://api.geocod.io/v1.12`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/download-distance-job-results.md) for the provider-specific parameters and requirements.

