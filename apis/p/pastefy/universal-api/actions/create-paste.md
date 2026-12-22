# Pastefy: Create Paste



```
POST https://connect.mindcloud.co/v2/universal/apps/pastefy/actions/create-paste/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pastefy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pastefy/actions/create-paste/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pastefy/actions/create-paste/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ai` | boolean | no |  |
| `content` | string | no |  |
| `encrypted` | boolean | no |  |
| `expireAt` | string | no |  |
| `folder` | string | no |  |
| `forkedFrom` | string | no |  |
| `tags[]` | array<string> | no |  |
| `title` | string | no |  |
| `type` | string | no |  |
| `visibility` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Pastefy API returns.

## Native endpoint

Through the native Pastefy API, this operation is `POST /paste` (base URL `https://pastefy.app/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-paste.md) for the provider-specific parameters and requirements.

