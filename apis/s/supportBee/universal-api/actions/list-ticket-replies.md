# SupportBee: List Ticket Replies

Retrieves replies for a SupportBee ticket.

```
POST https://connect.mindcloud.co/v2/universal/apps/supportBee/actions/list-ticket-replies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SupportBee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/supportBee/actions/list-ticket-replies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/supportBee/actions/list-ticket-replies/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `id` | number | yes | SupportBee ticket ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "replies": [
        [
          {}
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `replies[]` | array<object> |  |
| `replies[].attachmentsCount` | number |  |
| `replies[].bcc[]` | array |  |
| `replies[].cc[]` | array |  |
| `replies[].content` | object |  |
| `replies[].content.attachments[]` | array |  |
| `replies[].content.html` | string |  |
| `replies[].content.text` | string |  |
| `replies[].content.truncated` | boolean |  |
| `replies[].createdAt` | string |  |
| `replies[].historicalImport` | object |  |
| `replies[].id` | number |  |
| `replies[].merged` | boolean |  |
| `replies[].replier` | object |  |
| `replies[].replier.agent` | boolean |  |
| `replies[].replier.canMembersAccessGroupTickets` | object |  |
| `replies[].replier.email` | string |  |
| `replies[].replier.emailDomains[]` | array |  |
| `replies[].replier.firstName` | string |  |
| `replies[].replier.id` | number |  |
| `replies[].replier.lastName` | string |  |
| `replies[].replier.membersCount` | number |  |
| `replies[].replier.name` | string |  |
| `replies[].replier.picture` | object |  |
| `replies[].replier.picture.thumb128` | string |  |
| `replies[].replier.picture.thumb20` | string |  |
| `replies[].replier.picture.thumb24` | string |  |
| `replies[].replier.picture.thumb32` | string |  |
| `replies[].replier.picture.thumb48` | string |  |
| `replies[].replier.picture.thumb64` | string |  |
| `replies[].replier.role` | string |  |
| `replies[].replier.twoFactorAuthenticationEnabled` | boolean |  |
| `replies[].replier.type` | string |  |
| `replies[].summary` | string |  |
| `replies[].ticket` | object |  |
| `replies[].ticket.agentRepliesCount` | number |  |
| `replies[].ticket.commentsCount` | number |  |
| `replies[].ticket.id` | number |  |
| `replies[].ticket.repliesCount` | number |  |

## Native endpoint

Through the native SupportBee API, this operation is `GET /tickets/:id/replies` (base URL `https://{{credentials.company}}.supportbee.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-ticket-replies.md) for the provider-specific parameters and requirements.

