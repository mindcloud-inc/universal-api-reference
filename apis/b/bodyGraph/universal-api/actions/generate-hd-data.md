# BodyGraph: Generate HD Data

Retrieves Human Design chart data from BodyGraph.

```
POST https://connect.mindcloud.co/v2/universal/apps/bodyGraph/actions/generate-hd-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BodyGraph `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bodyGraph/actions/generate-hd-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "date": "2019-05-05 10:10",
    "timezone": "Europe/London"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bodyGraph/actions/generate-hd-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "date": "2019-05-05 10:10",
      "timezone": "Europe/London"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `date` | string | yes | Local date of birth. Format: Y-M-D H:I Example: `2019-05-05 10:10`. |
| `timezone` | string | yes | Timezone of place of birth. Example: `Europe/London`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `design` | string | no | Exact chart design title from your Chart Designs dashboard. Adds SVG output when provided. Example: `My Default Design`. |
| `language` | string | no | Exact language title from your Chart Content tool for localized output. Example: `English`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Channels": [
        "string"
      ],
      "ChartUrl": "https://example.com",
      "ConsciousCenters": [
        "string"
      ],
      "DefinedCenters": [
        "string"
      ],
      "Design": {},
      "Gates": [
        1
      ],
      "OpenCenters": [
        "string"
      ],
      "Personality": {},
      "Planets": [
        {}
      ],
      "Properties": {},
      "UnconsciousCenters": [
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
| `Channels` | array<string> |  |
| `ChartUrl` | string |  |
| `ConsciousCenters` | array<string> |  |
| `DefinedCenters` | array<string> |  |
| `Design` | object |  |
| `Gates` | array<number> |  |
| `OpenCenters` | array<string> |  |
| `Personality` | object |  |
| `Planets` | array<object> |  |
| `Properties` | object |  |
| `UnconsciousCenters` | array<string> |  |

## Native endpoint

Through the native BodyGraph API, this operation is `GET /v221006/hd-data` (base URL `https://api.bodygraphchart.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-hd-data.md) for the provider-specific parameters and requirements.

