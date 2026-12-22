# Electricity Maps: Get Past Range Fossil Carbon Intensity



```
POST https://connect.mindcloud.co/v2/universal/apps/electricityMaps/actions/get-past-range-fossil-carbon-intensity/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Electricity Maps `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/electricityMaps/actions/get-past-range-fossil-carbon-intensity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "zone": "string",
    "start": "string",
    "end": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/electricityMaps/actions/get-past-range-fossil-carbon-intensity/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "zone": "string",
      "start": "string",
      "end": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `zone` | string | yes |  |
| `start` | string | yes |  |
| `end` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_disclaimer": "string",
      "data": [
        {}
      ],
      "temporalGranularity": "string",
      "unit": "string",
      "zone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_disclaimer` | string |  |
| `data` | array<object> |  |
| `temporalGranularity` | string |  |
| `unit` | string |  |
| `zone` | string |  |

## Native endpoint

Through the native Electricity Maps API, this operation is `GET /carbon-intensity-fossil-only/past-range` (base URL `https://api.electricitymaps.com/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-past-range-fossil-carbon-intensity.md) for the provider-specific parameters and requirements.

