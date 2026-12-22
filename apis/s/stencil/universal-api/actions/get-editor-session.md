# Stencil: Get Editor Session



```
POST https://connect.mindcloud.co/v2/universal/apps/stencil/actions/get-editor-session/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stencil `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stencil/actions/get-editor-session/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sessionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stencil/actions/get-editor-session/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sessionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sessionId` | string | yes | Editor session ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "expiredAt": "2026-05-07T12:00:00.000Z",
      "permissions": {},
      "sessionId": "string",
      "sessionUrl": "https://example.com",
      "token": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `expiredAt` | date |  |
| `permissions` | object |  |
| `sessionId` | string |  |
| `sessionUrl` | string |  |
| `token` | string |  |

## Native endpoint

Through the native Stencil API, this operation is `GET /v1/editor/sessions/:session_id` (base URL `https://api.usestencil.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-editor-session.md) for the provider-specific parameters and requirements.

