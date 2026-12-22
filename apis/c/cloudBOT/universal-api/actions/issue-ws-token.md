# Cloud BOT: Issue WS Token

Issues a WebSocket token in Cloud BOT.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudBOT/actions/issue-ws-token/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloud BOT `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudBOT/actions/issue-ws-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "publicId": "string",
    "scopes[]": [
      "string"
    ],
    "keys[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudBOT/actions/issue-ws-token/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "publicId": "string",
      "scopes[]": ["string"],
      "keys[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `publicId` | string | yes |  |
| `scopes[]` | array<string> | yes |  |
| `keys[]` | array<string> | yes |  |
| `expire` | number | no | Default: `60`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "wsToken": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number | Response status code |
| `wsToken` | string | Temporary WS token |

## Native endpoint

Through the native Cloud BOT API, this operation is `POST /:public_id/ws_tokens` (base URL `https://api.c-bot.pro`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/issue-ws-token.md) for the provider-specific parameters and requirements.

