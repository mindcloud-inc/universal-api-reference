# Priority Matrix: Remove Project Tag

Removes a tag from a Priority Matrix project.

```
POST https://connect.mindcloud.co/v2/universal/apps/priorityMatrix/actions/remove-project-tag/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Priority Matrix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/priorityMatrix/actions/remove-project-tag/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "object": "string",
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/priorityMatrix/actions/remove-project-tag/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "object": "string",
      "name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `object` | string | yes | Project resource URI to untag. |
| `name` | string | yes | Tag name. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Priority Matrix API returns.

## Native endpoint

Through the native Priority Matrix API, this operation is `POST /api/v1/tag/` (base URL `https://sync.appfluence.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-project-tag.md) for the provider-specific parameters and requirements.

