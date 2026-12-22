# Landbot: Get Message Hook

Retrieves a message hook from a Landbot channel.

```
POST https://connect.mindcloud.co/v2/universal/apps/landbot/actions/get-message-hook/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Landbot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/landbot/actions/get-message-hook/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "channelId": 1,
    "hookId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/landbot/actions/get-message-hook/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "channelId": 1,
      "hookId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `channelId` | number | yes | Channel ID that owns the hook. |
| `hookId` | number | yes | Hook ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "channelId": 1,
      "createdAt": 1,
      "id": 1,
      "name": "Ava Chen",
      "token": "string",
      "updatedAt": 1,
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `channelId` | number |  |
| `createdAt` | number |  |
| `id` | number |  |
| `name` | string |  |
| `token` | string |  |
| `updatedAt` | number |  |
| `url` | string |  |

## Native endpoint

Through the native Landbot API, this operation is `GET /v1/channels/:channel_id/message_hooks/:hook_id/` (base URL `https://api.landbot.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-message-hook.md) for the provider-specific parameters and requirements.

