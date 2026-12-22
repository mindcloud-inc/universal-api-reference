# Crisp: Get Conversation

Retrieves a conversation from Crisp.

```
POST https://connect.mindcloud.co/v2/universal/apps/crisp/actions/get-conversation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Crisp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crisp/actions/get-conversation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "websiteId": "string",
    "sessionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/crisp/actions/get-conversation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "websiteId": "string",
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
| `websiteId` | string | yes | The website identifier. |
| `sessionId` | string | yes | The conversation session identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": {},
      "assigned": {},
      "availability": "string",
      "inboxId": "string",
      "isBlocked": true,
      "isVerified": true,
      "lastMessage": "string",
      "mentions": [
        "string"
      ],
      "meta": {},
      "peopleId": "string",
      "previewMessage": {},
      "sessionId": "string",
      "state": "string",
      "status": 1,
      "unread": {},
      "verifications": [
        {}
      ],
      "websiteId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | object |  |
| `assigned` | object |  |
| `availability` | string |  |
| `inboxId` | string |  |
| `isBlocked` | boolean |  |
| `isVerified` | boolean |  |
| `lastMessage` | string |  |
| `mentions` | array<string> |  |
| `meta` | object |  |
| `peopleId` | string |  |
| `previewMessage` | object |  |
| `sessionId` | string |  |
| `state` | string |  |
| `status` | number |  |
| `unread` | object |  |
| `verifications` | array<object> |  |
| `websiteId` | string |  |

## Native endpoint

Through the native Crisp API, this operation is `GET /website/:website_id/conversation/:session_id` (base URL `https://api.crisp.chat/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-conversation.md) for the provider-specific parameters and requirements.

