# Workflowy: Move Node

Moves a node to a new parent in Workflowy.

```
POST https://connect.mindcloud.co/v2/universal/apps/workflowy/actions/move-node/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Workflowy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/workflowy/actions/move-node/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/workflowy/actions/move-node/run', {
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
| `id` | string | yes | The identifier of the node to move. |
| `parentId` | string | no | The new parent node identifier or target key. |
| `position` | string | no | Where to place the moved node: top or bottom. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `status` | string | Workflowy operation status. |

## Native endpoint

Through the native Workflowy API, this operation is `POST /nodes/:id/move` (base URL `https://workflowy.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/move-node.md) for the provider-specific parameters and requirements.

