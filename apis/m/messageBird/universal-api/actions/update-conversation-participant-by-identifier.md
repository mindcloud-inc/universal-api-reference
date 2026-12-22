# MessageBird: Update Conversation Participant by Identifier



```
POST https://connect.mindcloud.co/v2/universal/apps/messageBird/actions/update-conversation-participant-by-identifier/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MessageBird `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/messageBird/actions/update-conversation-participant-by-identifier/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "string",
    "conversationId": "string",
    "identifierKey": "string",
    "identifierValue": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/messageBird/actions/update-conversation-participant-by-identifier/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": "string",
      "conversationId": "string",
      "identifierKey": "string",
      "identifierValue": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workspaceId` | string | yes | The Bird workspace ID that owns the conversation. |
| `conversationId` | string | yes | The Bird conversation ID that owns the participant. |
| `identifierKey` | string | yes | The participant identifier key, such as emailaddress or phonenumber. |
| `identifierValue` | string | yes | The participant identifier value to match. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "avatarUrl": "https://example.com",
      "contact": {},
      "displayName": "Ava Chen",
      "id": "string",
      "status": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avatarUrl` | string | An URL to the participant's avatar. |
| `contact` | object | The participant's contact information. For more information on identifier keys and values, please refer to the "Conversation Participants" page. |
| `displayName` | string | The participant's name. |
| `id` | string | Participant ID, the meaning of this field depends on `type`. If `type` is `user` then it's a user ID, if `type` is `contact` then it's a contact ID, if `type` is `accessKey` then it's the access key ID, and so on. |
| `status` | string | Participant status in the conversation. `pending` means it's pending approval, `invited` means it's pending acceptance from the participant, and `active` means the participant can send and receive messages. |
| `type` | string | Participant type. The main ones are `user`, `contact`, and `agent`. `user` is a user belonging to your Bird workspace, `contact` is one of your customers, `agent` is a customer service agent, and the remaining types represent system participants. |

## Native endpoint

Through the native MessageBird API, this operation is `PATCH /workspaces/:workspaceId/conversations/:conversationId/participants/:identifierKey/:identifierValue` (base URL `https://api.bird.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-conversation-participant-by-identifier.md) for the provider-specific parameters and requirements.

