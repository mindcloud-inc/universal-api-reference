# Morningmate: List Chat Rooms

Retrieves chat rooms for a Morningmate participant.

```
POST https://connect.mindcloud.co/v2/universal/apps/morningmate/actions/list-chat-rooms/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Morningmate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/morningmate/actions/list-chat-rooms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "participantId": "apps@mindcloud.co"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/morningmate/actions/list-chat-rooms/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "participantId": "apps@mindcloud.co"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `participantId` | string | yes | Morningmate participant user ID Example: `apps@mindcloud.co`. |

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

Through the native Morningmate API, this operation is `GET /v1/chats/participants/[:participantId]` (base URL `https://api.morningmate.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-chat-rooms.md) for the provider-specific parameters and requirements.

