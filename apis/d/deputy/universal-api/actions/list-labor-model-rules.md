# Deputy: List Labor Model Rules

Retrieves labor model rules from Deputy.

```
POST https://connect.mindcloud.co/v2/universal/apps/deputy/actions/list-labor-model-rules/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Deputy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deputy/actions/list-labor-model-rules/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "locationId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deputy/actions/list-labor-model-rules/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "locationId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `locationId` | number | yes | Deputy location ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "area": 1,
      "buffers": {},
      "coverage": 1,
      "id": "string",
      "laborAmount": 1,
      "maxLabor": 1,
      "maxMetricAmount": 1,
      "metric": "string",
      "metricAmount": "string",
      "metricValueType": "string",
      "minLabor": 1,
      "steps": [
        {}
      ],
      "subMetric": "string",
      "timeframe": 1,
      "useBuffers": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `area` | number |  |
| `buffers` | object |  |
| `coverage` | number |  |
| `id` | string |  |
| `laborAmount` | number |  |
| `maxLabor` | number |  |
| `maxMetricAmount` | number |  |
| `metric` | string |  |
| `metricAmount` | string |  |
| `metricValueType` | string |  |
| `minLabor` | number |  |
| `steps` | array<object> |  |
| `subMetric` | string |  |
| `timeframe` | number |  |
| `useBuffers` | boolean |  |

## Native endpoint

Through the native Deputy API, this operation is `GET /api/v2/labor-model/location/:locationId/rules` (base URL `https://{{credentials.endpoint}}.deputy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-labor-model-rules.md) for the provider-specific parameters and requirements.

