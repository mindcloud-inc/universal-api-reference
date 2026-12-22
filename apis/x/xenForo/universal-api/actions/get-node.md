# XenForo: Get Node

Retrieves the specified node from XenForo.

```
POST https://connect.mindcloud.co/v2/universal/apps/xenForo/actions/get-node/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a XenForo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xenForo/actions/get-node/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "2"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xenForo/actions/get-node/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "2"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | ID of the node to retrieve. Example: `2`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "node": {
        "node_id": 1,
        "node_type_id": "string",
        "parent_node_id": 1,
        "title": "string",
        "view_url": "https://example.com"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `node.node_id` | number |  |
| `node.node_type_id` | string |  |
| `node.parent_node_id` | number |  |
| `node.title` | string |  |
| `node.view_url` | string |  |

## Native endpoint

Through the native XenForo API, this operation is `GET /nodes/:id/` (base URL `{{credentials.baseUrl}}/2310/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-node.md) for the provider-specific parameters and requirements.

