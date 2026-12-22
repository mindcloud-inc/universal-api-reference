# Workflowy: Retrieve Node

Retrieves a Workflowy node by target or ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/workflowy/actions/retrieve-node/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Workflowy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/workflowy/actions/retrieve-node/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/workflowy/actions/retrieve-node/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The identifier of the node to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "node": {
        "completed": true,
        "completedAt": 1,
        "createdAt": 1,
        "data": {
          "layoutMode": "string"
        },
        "id": "string",
        "modifiedAt": 1,
        "name": "Ava Chen",
        "note": "string",
        "parentId": "string",
        "priority": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `node.completed` | boolean | Whether the node is completed. |
| `node.completedAt` | number | Unix timestamp when the node was completed, when applicable. |
| `node.createdAt` | number | Unix timestamp when the node was created. |
| `node.data.layoutMode` | string | The node layout mode. |
| `node.id` | string | The unique identifier of the node. |
| `node.modifiedAt` | number | Unix timestamp when the node was last modified. |
| `node.name` | string | The node title. |
| `node.note` | string | The note content attached to the node, when present. |
| `node.parentId` | string | The identifier of the parent node or target. |
| `node.priority` | number | The Workflowy display priority for the node. |

## Native endpoint

Through the native Workflowy API, this operation is `GET /nodes/:id` (base URL `https://workflowy.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-node.md) for the provider-specific parameters and requirements.

