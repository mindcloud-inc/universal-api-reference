# OnceOnly: Create or Update Tool

Creates or updates a tool in OnceOnly.

```
POST https://connect.mindcloud.co/v2/universal/apps/onceOnly/actions/create-or-update-tool/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OnceOnly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/onceOnly/actions/create-or-update-tool/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen",
    "scopeId": "global",
    "url": "https://example.com",
    "auth": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/onceOnly/actions/create-or-update-tool/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen",
      "scopeId": "global",
      "url": "https://example.com",
      "auth": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Tool name. |
| `scopeId` | string | yes | Tool scope, such as global or agent:agent_id. Default: `global`. |
| `url` | string | yes | Tool endpoint URL. |
| `auth` | object | yes | Auth object. Set type to hmac_sha256 and include secret. |
| `timeoutMs` | number | no | Request timeout in milliseconds. Default: `15000`. |
| `maxRetries` | number | no | Retry count. Default: `2`. |
| `enabled` | boolean | no | Whether the tool is enabled. Default: `true`. |
| `description` | string | no | Optional tool description. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native OnceOnly API returns.

## Native endpoint

Through the native OnceOnly API, this operation is `POST /v1/tools` (base URL `https://api.onceonly.tech`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-or-update-tool.md) for the provider-specific parameters and requirements.

