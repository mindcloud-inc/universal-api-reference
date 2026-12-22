# Electricity Maps: Get Past Carbon Free Energy



```
POST https://connect.mindcloud.co/v2/universal/apps/electricityMaps/actions/get-past-carbon-free-energy/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Electricity Maps `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/electricityMaps/actions/get-past-carbon-free-energy/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "zone": "string",
    "datetime": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/electricityMaps/actions/get-past-carbon-free-energy/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "zone": "string",
      "datetime": "string"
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
| `datetime` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_disclaimer": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "datetime": "2026-05-07T12:00:00.000Z",
      "estimationMethod": "string",
      "isEstimated": true,
      "temporalGranularity": "string",
      "unit": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "value": 1,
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
| `createdAt` | date |  |
| `datetime` | date |  |
| `estimationMethod` | string |  |
| `isEstimated` | boolean |  |
| `temporalGranularity` | string |  |
| `unit` | string |  |
| `updatedAt` | date |  |
| `value` | number |  |
| `zone` | string |  |

## Native endpoint

Through the native Electricity Maps API, this operation is `GET /carbon-free-energy/past` (base URL `https://api.electricitymaps.com/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-past-carbon-free-energy.md) for the provider-specific parameters and requirements.

