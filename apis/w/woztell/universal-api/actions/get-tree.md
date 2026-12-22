# Woztell: Get Tree

Retrieves a tree from your Woztell workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/woztell/actions/get-tree/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Woztell `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/woztell/actions/get-tree/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "variables.treeId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/woztell/actions/get-tree/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "variables.treeId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables.treeId` | string | yes | Tree id in Stella. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "apiViewer": {
          "tree": {
            "_id": "string",
            "appId": "string",
            "createdAt": 1,
            "description": "string",
            "etag": "string",
            "id": "string",
            "name": "Ava Chen",
            "system": true,
            "type": "string",
            "updatedAt": 1,
            "version": 1,
            "versionAlias": "string"
          }
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.apiViewer.tree._id` | string |  |
| `data.apiViewer.tree.appId` | string |  |
| `data.apiViewer.tree.createdAt` | number |  |
| `data.apiViewer.tree.description` | string |  |
| `data.apiViewer.tree.etag` | string |  |
| `data.apiViewer.tree.id` | string |  |
| `data.apiViewer.tree.name` | string |  |
| `data.apiViewer.tree.system` | boolean |  |
| `data.apiViewer.tree.type` | string |  |
| `data.apiViewer.tree.updatedAt` | number |  |
| `data.apiViewer.tree.version` | number |  |
| `data.apiViewer.tree.versionAlias` | string |  |

## Native endpoint

Through the native Woztell API, this operation is `POST /` (base URL `https://open.api.woztell.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-tree.md) for the provider-specific parameters and requirements.

