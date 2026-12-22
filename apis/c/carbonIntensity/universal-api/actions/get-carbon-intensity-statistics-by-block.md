# Carbon Intensity: Get Carbon Intensity Statistics By Block

Retrieves block-based carbon intensity statistics between two datetimes.

```
POST https://connect.mindcloud.co/v2/universal/apps/carbonIntensity/actions/get-carbon-intensity-statistics-by-block/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Carbon Intensity `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/carbonIntensity/actions/get-carbon-intensity-statistics-by-block/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "from": "2026-04-12T12:00Z",
    "to": "2026-04-12T12:00Z",
    "block": "24h"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/carbonIntensity/actions/get-carbon-intensity-statistics-by-block/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "from": "2026-04-12T12:00Z",
      "to": "2026-04-12T12:00Z",
      "block": "24h"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | string | yes | Datetime in ISO-8601 format YYYY-MM-DDThh:mmZ exactly as required by the API path. Example: `2026-04-12T12:00Z`. |
| `to` | string | yes | Datetime in ISO-8601 format YYYY-MM-DDThh:mmZ exactly as required by the API path. Example: `2026-04-12T12:00Z`. |
| `block` | string | yes | Aggregation block. Verified runtime example: 24h. Example: `24h`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "from": "string",
          "intensity": {
            "average": 1,
            "index": "string",
            "max": 1,
            "min": 1
          },
          "to": "string"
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
| `data` | array<object> |  |
| `data[].from` | string |  |
| `data[].intensity` | object |  |
| `data[].intensity.average` | number |  |
| `data[].intensity.index` | string |  |
| `data[].intensity.max` | number |  |
| `data[].intensity.min` | number |  |
| `data[].to` | string |  |

## Native endpoint

Through the native Carbon Intensity API, this operation is `GET /intensity/stats/:from/:to/:block` (base URL `https://api.carbonintensity.org.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-carbon-intensity-statistics-by-block.md) for the provider-specific parameters and requirements.

