# Electricity Maps: Get Latest Carbon Intensity



```
POST https://connect.mindcloud.co/v2/universal/apps/electricityMaps/actions/get-latest-carbon-intensity/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Electricity Maps `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/electricityMaps/actions/get-latest-carbon-intensity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "zone": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/electricityMaps/actions/get-latest-carbon-intensity/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "zone": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `disableEstimations` | boolean | no | When true, only measured data is returned. |
| `emissionFactorType` | list | no | Choose lifecycle or direct emission factors. One of: `0`, `1`. |
| `temporalGranularity` | list | no | Requested time granularity. One of: `0`, `1`, `2`. |
| `zone` | string | yes | Zone key to query, for example BR-S. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_disclaimer": "string",
      "carbonIntensity": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "datetime": "2026-05-07T12:00:00.000Z",
      "emissionFactorType": "string",
      "estimationMethod": "string",
      "isEstimated": true,
      "temporalGranularity": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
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
| `carbonIntensity` | number |  |
| `createdAt` | date |  |
| `datetime` | date |  |
| `emissionFactorType` | string |  |
| `estimationMethod` | string |  |
| `isEstimated` | boolean |  |
| `temporalGranularity` | string |  |
| `updatedAt` | date |  |
| `zone` | string |  |

## Native endpoint

Through the native Electricity Maps API, this operation is `GET /carbon-intensity/latest` (base URL `https://api.electricitymaps.com/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-latest-carbon-intensity.md) for the provider-specific parameters and requirements.

