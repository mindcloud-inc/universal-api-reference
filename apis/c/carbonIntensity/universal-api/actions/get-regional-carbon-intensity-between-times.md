# Carbon Intensity: Get Regional Carbon Intensity Between Times

Retrieves regional carbon intensity between two specified datetimes.

```
POST https://connect.mindcloud.co/v2/universal/apps/carbonIntensity/actions/get-regional-carbon-intensity-between-times/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Carbon Intensity `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/carbonIntensity/actions/get-regional-carbon-intensity-between-times/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "from": "2026-04-12T12:00Z",
    "to": "2026-04-12T12:00Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/carbonIntensity/actions/get-regional-carbon-intensity-between-times/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "from": "2026-04-12T12:00Z",
      "to": "2026-04-12T12:00Z"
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "from": "string",
          "regions": [
            {
              "dnoregion": "string",
              "generationmix": [
                {
                  "fuel": "string",
                  "perc": 1
                }
              ],
              "intensity": {
                "actual": 1,
                "forecast": 1,
                "index": "string"
              },
              "regionid": 1,
              "shortname": "Ava Chen"
            }
          ],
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
| `data[].regions` | array<object> |  |
| `data[].regions[].dnoregion` | string |  |
| `data[].regions[].generationmix` | array<object> |  |
| `data[].regions[].generationmix[].fuel` | string |  |
| `data[].regions[].generationmix[].perc` | number |  |
| `data[].regions[].intensity` | object |  |
| `data[].regions[].intensity.actual` | number |  |
| `data[].regions[].intensity.forecast` | number |  |
| `data[].regions[].intensity.index` | string |  |
| `data[].regions[].regionid` | number |  |
| `data[].regions[].shortname` | string |  |
| `data[].to` | string |  |

## Native endpoint

Through the native Carbon Intensity API, this operation is `GET /regional/intensity/:from/:to` (base URL `https://api.carbonintensity.org.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-regional-carbon-intensity-between-times.md) for the provider-specific parameters and requirements.

