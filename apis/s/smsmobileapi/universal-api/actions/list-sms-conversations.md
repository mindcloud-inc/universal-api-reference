# Smsmobileapi: List SMS Conversations

Retrieves SMS conversations from Smsmobileapi.

```
POST https://connect.mindcloud.co/v2/universal/apps/smsmobileapi/actions/list-sms-conversations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Smsmobileapi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smsmobileapi/actions/list-sms-conversations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "origineConversation": "received"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smsmobileapi/actions/list-sms-conversations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "origineConversation": "received"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `origineConversation` | list | yes | Choose whether the conversation list is seeded from received or sent SMS logs. One of: `received`, `sent`. |
| `numero` | string | no | Filter to one specific phone number. |
| `date_from` | date | no | Only include conversations and messages from this date forward. |
| `date_to` | date | no | Only include conversations and messages up to this date. |
| `sort` | list | no | Sort the conversation list ascending or descending. One of: `ASC`, `DESC`. |
| `limit` | number | no | Maximum number of conversations to return when a phone number is not provided. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "conversations": [
        {}
      ],
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `conversations` | array<object> | Conversation rows grouped by phone number. |
| `success` | boolean | Whether the conversation lookup succeeded. |

## Native endpoint

Through the native Smsmobileapi API, this operation is `GET /conversation/sms/list/` (base URL `https://api.smsmobileapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-sms-conversations.md) for the provider-specific parameters and requirements.

