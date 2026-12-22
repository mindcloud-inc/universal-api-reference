# Tinybird: Update Pipe Node



```
POST https://connect.mindcloud.co/v2/universal/apps/tinybird/actions/update-pipe-node/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tinybird `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tinybird/actions/update-pipe-node/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen",
    "node": "string",
    "sql": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tinybird/actions/update-pipe-node/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen",
      "node": "string",
      "sql": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `description` | string | no | Optional new node description |
| `name` | string | yes | The pipe name to target. |
| `newNodeName` | string | no | Optional new node name |
| `node` | string | yes | The pipe node name to target. |
| `sql` | string | yes | Replacement SQL for the transformation node |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Tinybird API returns.

## Native endpoint

Through the native Tinybird API, this operation is `PUT v0/pipes/:name/nodes/:node` (base URL `{{credentials.apiHost}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-pipe-node.md) for the provider-specific parameters and requirements.

