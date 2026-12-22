# Port API AI: Aggregate Entities Over Time

Retrieves entity aggregates over time from Port.

```
POST https://connect.mindcloud.co/v2/universal/apps/portAPIAI/actions/aggregate-entities-over-time/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Port API AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/portAPIAI/actions/aggregate-entities-over-time/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "aggregationType": "string",
    "blueprint": "string",
    "func": "string",
    "properties[]": [
      "string"
    ],
    "measureTimeBy": "string",
    "query": {},
    "timeInterval": "string",
    "timeRange": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/portAPIAI/actions/aggregate-entities-over-time/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "aggregationType": "string",
      "blueprint": "string",
      "func": "string",
      "properties[]": ["string"],
      "measureTimeBy": "string",
      "query": {},
      "timeInterval": "string",
      "timeRange": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `aggregationType` | string | yes | Aggregation mode discriminator for Port aggregate-over-time |
| `blueprint` | string | yes | Blueprint identifier |
| `func` | string | yes | Aggregation function |
| `properties[]` | array<string> | yes | Property paths to aggregate |
| `measureTimeBy` | string | yes | Time property path used for bucketing |
| `query` | object | yes | Port search query object |
| `timeInterval` | string | yes | Bucket interval |
| `timeRange` | object | yes | Preset time range object |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ok": true,
      "result": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ok` | boolean |  |
| `result` | object |  |

## Native endpoint

Through the native Port API AI API, this operation is `POST /entities/aggregate-over-time` (base URL `https://api.port.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/aggregate-entities-over-time.md) for the provider-specific parameters and requirements.

