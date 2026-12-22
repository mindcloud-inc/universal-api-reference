# respond.io: Assign Or Unassign Conversation

Updates a conversation assignee in respond.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/respondio/actions/assign-or-unassign-conversation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a respond.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/respondio/actions/assign-or-unassign-conversation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "assignee": "string",
    "identifier": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/respondio/actions/assign-or-unassign-conversation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "assignee": "string",
      "identifier": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `assignee` | string | yes | Assignee user identifier or null to unassign. |
| `identifier` | string | yes | Contact identifier (id:, email:, or phone:). |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contactId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contactId` | number |  |

## Native endpoint

Through the native respond.io API, this operation is `POST /contact/:identifier/conversation/assignee` (base URL `https://api.respond.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/assign-or-unassign-conversation.md) for the provider-specific parameters and requirements.

