# WotNot: Change Conversation Assignee To Team

Updates a conversation assignee to a team in WotNot.

```
POST https://connect.mindcloud.co/v2/universal/apps/wotNot/actions/change-conversation-assignee-to-team/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WotNot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wotNot/actions/change-conversation-assignee-to-team/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "conversationId": "string",
    "team.by": "string",
    "team.to": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wotNot/actions/change-conversation-assignee-to-team/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "conversationId": "string",
      "team.by": "string",
      "team.to": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `conversationId` | string | yes | Conversation ID |
| `team.by` | string | yes | Current assignee email |
| `team.to` | string | yes | Existing target team name |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native WotNot API returns.

## Native endpoint

Through the native WotNot API, this operation is `POST /api/v1/conversation/:conversation_id/events` (base URL `https://api.wotnot.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/change-conversation-assignee-to-team.md) for the provider-specific parameters and requirements.

