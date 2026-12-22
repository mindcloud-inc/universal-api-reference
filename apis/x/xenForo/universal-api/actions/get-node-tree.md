# XenForo: Get Node Tree

Retrieves the node tree from XenForo.

```
POST https://connect.mindcloud.co/v2/universal/apps/xenForo/actions/get-node-tree/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a XenForo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xenForo/actions/get-node-tree/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xenForo/actions/get-node-tree/run', {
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
      "nodes": [
        {
          "node_id": 1,
          "node_type_id": "string",
          "parent_node_id": 1,
          "title": "string",
          "view_url": "https://example.com"
        }
      ],
      "tree_map": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `nodes` | array<object> |  |
| `nodes[].node_id` | number |  |
| `nodes[].node_type_id` | string |  |
| `nodes[].parent_node_id` | number |  |
| `nodes[].title` | string |  |
| `nodes[].view_url` | string |  |
| `tree_map` | array<object> |  |

## Native endpoint

Through the native XenForo API, this operation is `GET /nodes/` (base URL `{{credentials.baseUrl}}/2310/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-node-tree.md) for the provider-specific parameters and requirements.

