# Hey Reach: Get Conversation

Retrieves a LinkedIn conversation from Hey Reach.

```
POST https://connect.mindcloud.co/v2/universal/apps/heyReach/actions/get-conversation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hey Reach `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/heyReach/actions/get-conversation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": 1,
    "conversationId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/heyReach/actions/get-conversation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": 1,
      "conversationId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | number | yes |  |
| `conversationId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "blockedByMe": "string",
      "blockedByParticipant": "string",
      "campaignId": "string",
      "correspondentProfile": {},
      "groupChat": "string",
      "id": "string",
      "lastMessageAt": "string",
      "lastMessageSender": "string",
      "lastMessageText": "string",
      "linkedInAccount": {},
      "linkedInAccountId": "https://example.com",
      "messages": [
        {}
      ],
      "read": "string",
      "totalMessages": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `blockedByMe` | string |  |
| `blockedByParticipant` | string |  |
| `campaignId` | string |  |
| `correspondentProfile` | object |  |
| `groupChat` | string |  |
| `id` | string |  |
| `lastMessageAt` | string |  |
| `lastMessageSender` | string |  |
| `lastMessageText` | string |  |
| `linkedInAccount` | object |  |
| `linkedInAccountId` | string |  |
| `messages` | array<object> |  |
| `read` | string |  |
| `totalMessages` | string |  |

## Native endpoint

Through the native Hey Reach API, this operation is `GET /api/public/inbox/GetChatroom/:accountId/:conversationId` (base URL `https://api.heyreach.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-conversation.md) for the provider-specific parameters and requirements.

