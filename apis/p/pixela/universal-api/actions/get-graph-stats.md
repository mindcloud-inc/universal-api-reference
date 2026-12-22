# Pixela: Get Graph Stats

Retrieves statistics for a Pixela graph.

```
POST https://connect.mindcloud.co/v2/universal/apps/pixela/actions/get-graph-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pixela `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pixela/actions/get-graph-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "username": "Ava Chen",
    "graph_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pixela/actions/get-graph-stats/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "username": "Ava Chen",
      "graph_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `username` | string | yes | Pixela username in the request path. |
| `graph_id` | string | yes | Pixela graph identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "avgQuantity": 1,
      "maxDate": "string",
      "maxQuantity": 1,
      "minDate": "string",
      "minQuantity": 1,
      "todaysQuantity": 1,
      "totalPixelsCount": 1,
      "totalQuantity": 1,
      "yesterdayQuantity": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avgQuantity` | number |  |
| `maxDate` | string |  |
| `maxQuantity` | number |  |
| `minDate` | string |  |
| `minQuantity` | number |  |
| `todaysQuantity` | number |  |
| `totalPixelsCount` | number |  |
| `totalQuantity` | number |  |
| `yesterdayQuantity` | number |  |

## Native endpoint

Through the native Pixela API, this operation is `GET /v1/users/:username/graphs/:graphID/stats` (base URL `https://pixe.la`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-graph-stats.md) for the provider-specific parameters and requirements.

