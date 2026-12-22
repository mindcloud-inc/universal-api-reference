# AITable.ai: Delete Embedded Link

Deletes an existing embedded link from AITable.ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/aITableai/actions/delete-embedded-link/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AITable.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aITableai/actions/delete-embedded-link/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "spaceId": "string",
    "nodeId": "string",
    "linkId": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aITableai/actions/delete-embedded-link/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "spaceId": "string",
      "nodeId": "string",
      "linkId": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `spaceId` | string | yes | AITable space ID containing the node. |
| `nodeId` | string | yes | AITable node ID containing the embedded link. |
| `linkId` | string | yes | Embedded link ID to delete. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native AITable.ai API returns.

## Native endpoint

Through the native AITable.ai API, this operation is `DELETE /fusion/v1/spaces/:spaceId/nodes/:nodeId/embedlinks/:linkId` (base URL `https://aitable.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-embedded-link.md) for the provider-specific parameters and requirements.

