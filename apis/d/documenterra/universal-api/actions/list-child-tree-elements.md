# Documenterra: List Child Tree Elements

Retrieves child page tree elements from Documenterra.

```
POST https://connect.mindcloud.co/v2/universal/apps/documenterra/actions/list-child-tree-elements/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Documenterra `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/documenterra/actions/list-child-tree-elements/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string",
    "tocNodeId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/documenterra/actions/list-child-tree-elements/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string",
      "tocNodeId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `isRecursive` | boolean | no | Whether to fetch descendants recursively. |
| `projectId` | string | yes | Documenterra project identifier. |
| `tocNodeId` | string | yes | Documenterra parent tree node identifier. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Documenterra API returns.

## Native endpoint

Through the native Documenterra API, this operation is `GET /projects/:projectId/toc/nodes/:tocNodeId/children` (base URL `https://mindclouddocumenterra.try.documenterra.net/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-child-tree-elements.md) for the provider-specific parameters and requirements.

