# EARLY: Create Mention

Creates a new mention in EARLY.

```
POST https://connect.mindcloud.co/v2/universal/apps/eARLY/actions/create-mention/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EARLY `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eARLY/actions/create-mention/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "key": "string",
    "label": "string",
    "scope": "string",
    "folderId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eARLY/actions/create-mention/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "key": "string",
      "label": "string",
      "scope": "string",
      "folderId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `key` | string | yes | External mention key. |
| `label` | string | yes | Mention label. |
| `scope` | string | yes | Mention scope. |
| `folderId` | string | yes | Folder ID. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native EARLY API returns.

## Native endpoint

Through the native EARLY API, this operation is `POST /api/v4/mentions` (base URL `https://api.early.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-mention.md) for the provider-specific parameters and requirements.

