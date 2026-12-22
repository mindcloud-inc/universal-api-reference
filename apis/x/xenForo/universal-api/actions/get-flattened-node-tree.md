# XenForo: Get Flattened Node Tree

Retrieves the flattened node tree from XenForo.

```
POST https://connect.mindcloud.co/v2/universal/apps/xenForo/actions/get-flattened-node-tree/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a XenForo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xenForo/actions/get-flattened-node-tree/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xenForo/actions/get-flattened-node-tree/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "nodes_flat": [
        {
          "depth": 1,
          "node": {
            "node_id": 1,
            "node_type_id": "string",
            "title": "string"
          }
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
| `nodes_flat` | array<object> |  |
| `nodes_flat[].depth` | number |  |
| `nodes_flat[].node.node_id` | number |  |
| `nodes_flat[].node.node_type_id` | string |  |
| `nodes_flat[].node.title` | string |  |

## Native endpoint

Through the native XenForo API, this operation is `GET /nodes/flattened` (base URL `{{credentials.baseUrl}}/2310/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-flattened-node-tree.md) for the provider-specific parameters and requirements.

