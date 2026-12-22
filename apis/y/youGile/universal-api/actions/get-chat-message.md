# YouGile: Get chat message

Retrieves a chat message from YouGile.

```
POST https://connect.mindcloud.co/v2/universal/apps/youGile/actions/get-chat-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a YouGile `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/youGile/actions/get-chat-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "chatId": "string",
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/youGile/actions/get-chat-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "chatId": "string",
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `chatId` | string | yes | The YouGile chat ID. |
| `id` | number | yes | The YouGile message ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deleted": true,
      "editTimestamp": 1,
      "fromUserId": "string",
      "id": 1,
      "label": "string",
      "reactions": {},
      "text": "string",
      "textHtml": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deleted` | boolean |  |
| `editTimestamp` | number |  |
| `fromUserId` | string |  |
| `id` | number |  |
| `label` | string |  |
| `reactions` | object |  |
| `text` | string |  |
| `textHtml` | string |  |

## Native endpoint

Through the native YouGile API, this operation is `GET /chats/:chatId/messages/:id` (base URL `{{credentials.companyDomain}}/api-v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-chat-message.md) for the provider-specific parameters and requirements.

