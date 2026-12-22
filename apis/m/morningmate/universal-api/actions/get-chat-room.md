# Morningmate: Get Chat Room

Retrieves a chat room from Morningmate by room ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/morningmate/actions/get-chat-room/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Morningmate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/morningmate/actions/get-chat-room/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "roomId": "12345"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/morningmate/actions/get-chat-room/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "roomId": "12345"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `roomId` | number | yes | Morningmate numeric chat room ID Example: `12345`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "registerId": "string",
      "registerName": "Ava Chen",
      "roomId": "string",
      "title": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `registerId` | string | Register ID. |
| `registerName` | string | Register name. |
| `roomId` | string | Chat room ID. |
| `title` | string | Chat room title. |
| `type` | string | Chat room type. |

## Native endpoint

Through the native Morningmate API, this operation is `GET /v1/chats/[:roomId]` (base URL `https://api.morningmate.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-chat-room.md) for the provider-specific parameters and requirements.

