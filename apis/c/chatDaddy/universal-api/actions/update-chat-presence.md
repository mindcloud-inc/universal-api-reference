# ChatDaddy: Update Chat Presence

Updates a chat's presence in ChatDaddy.

```
POST https://connect.mindcloud.co/v2/universal/apps/chatDaddy/actions/update-chat-presence/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChatDaddy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatDaddy/actions/update-chat-presence/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": "acc_9d2c3b61-174e-42c5-be_0804",
    "id": "sample-chat-id",
    "presence": "available"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatDaddy/actions/update-chat-presence/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": "acc_9d2c3b61-174e-42c5-be_0804",
      "id": "sample-chat-id",
      "presence": "available"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | string | yes | Account identifier for the chat. Default: `acc_9d2c3b61-174e-42c5-be_0804`. |
| `id` | string | yes | Chat identifier to update presence for. Default: `sample-chat-id`. |
| `presence` | string | yes | Presence state to publish for the chat. Default: `available`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | boolean | Whether the chat presence update completed successfully. |

## Native endpoint

Through the native ChatDaddy API, this operation is `POST /chats/{accountId}/{id}/presence` (base URL `https://api.chatdaddy.tech/im`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-chat-presence.md) for the provider-specific parameters and requirements.

