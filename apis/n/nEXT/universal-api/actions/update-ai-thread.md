# NEXT: Update AI Thread

Updates an existing AI thread in NEXT.

```
POST https://connect.mindcloud.co/v2/universal/apps/nEXT/actions/update-ai-thread/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NEXT `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nEXT/actions/update-ai-thread/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nEXT/actions/update-ai-thread/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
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
| `id` | string | yes | The AI thread ID. |
| `name` | string | yes | Updated AI thread name. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native NEXT API returns.

## Native endpoint

Through the native NEXT API, this operation is `PUT /ai-threads/:id` (base URL `https://rest.eu-west-1.nextapp.co/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-ai-thread.md) for the provider-specific parameters and requirements.

