# Port API AI: Aggregate Entities

Retrieves aggregated entities from Port.

```
POST https://connect.mindcloud.co/v2/universal/apps/portAPIAI/actions/aggregate-entities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Port API AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/portAPIAI/actions/aggregate-entities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "func": "string",
    "query": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/portAPIAI/actions/aggregate-entities/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "func": "string",
      "query": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `func` | string | yes | Aggregate function |
| `query` | object | yes | Aggregate query |

## Response

```json
{
  "success": true,
  "data": [
    {
      "matchingBlueprints": [
        "string"
      ],
      "ok": true,
      "result": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `matchingBlueprints` | array<string> |  |
| `ok` | boolean |  |
| `result` | number |  |

## Native endpoint

Through the native Port API AI API, this operation is `POST /entities/aggregate` (base URL `https://api.port.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/aggregate-entities.md) for the provider-specific parameters and requirements.

