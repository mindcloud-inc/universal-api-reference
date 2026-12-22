# SupportBee: List Tickets

Retrieves tickets from SupportBee.

```
POST https://connect.mindcloud.co/v2/universal/apps/supportBee/actions/list-tickets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SupportBee `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/supportBee/actions/list-tickets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/supportBee/actions/list-tickets/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `archived` | string | no | If true, retrieves archived tickets only. If false, archived tickets are excluded. If any, archived tickets are included. |
| `spam` | boolean | no | If true, retrieves tickets marked as spam. |
| `trash` | boolean | no | If true, retrieves tickets that are trashed. |
| `replies` | boolean | no | Filter to tickets with replies or without replies. |
| `maxReplies` | number | no | Retrieve tickets with a specific number of replies. Cannot be used with replies=false. |
| `assignedUser` | string | no | Use me, any, none, or a SupportBee agent ID. |
| `assignedTeam` | string | no | Use mine, none, or a SupportBee team ID. |
| `label` | string | no | Retrieve only tickets with the specified label name. |
| `since` | date | no | Retrieve tickets whose last activity is after the provided date, date-time, or timestamp. |
| `until` | date | no | Retrieve tickets whose last activity is before the provided date, date-time, or timestamp. |
| `sortBy` | string | no | Sort tickets by last_activity or creation_time. |
| `requesterEmails` | string | no | Comma-separated requester email addresses. |
| `totalOnly` | boolean | no | Return only the total number of matching tickets. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "currentPage": 1,
      "perPage": 1,
      "tickets": [
        [
          {}
        ]
      ],
      "total": 1,
      "totalPages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currentPage` | number |  |
| `perPage` | number |  |
| `tickets[]` | array<object> |  |
| `tickets[].agentRepliesCount` | number |  |
| `tickets[].archived` | boolean |  |
| `tickets[].attachmentsCount` | number |  |
| `tickets[].bcc[]` | array |  |
| `tickets[].cc[]` | array |  |
| `tickets[].commentsCount` | number |  |
| `tickets[].content` | object |  |
| `tickets[].content.attachments[]` | array |  |
| `tickets[].content.html` | string |  |
| `tickets[].content.text` | string |  |
| `tickets[].content.truncated` | boolean |  |
| `tickets[].createdAt` | string |  |
| `tickets[].currentTeamAssignee` | object |  |
| `tickets[].currentUserAssignee` | object |  |
| `tickets[].customerRating` | object |  |
| `tickets[].draft` | boolean |  |
| `tickets[].historicalImport` | object |  |
| `tickets[].id` | number |  |
| `tickets[].labels[]` | array |  |
| `tickets[].lastActivityAt` | string |  |
| `tickets[].lastReplyAt` | string |  |
| `tickets[].notifyRequester` | boolean |  |
| `tickets[].private` | boolean |  |
| `tickets[].repliesCount` | number |  |
| `tickets[].requester` | object |  |
| `tickets[].requester.agent` | boolean |  |
| `tickets[].requester.canMembersAccessGroupTickets` | object |  |
| `tickets[].requester.email` | string |  |
| `tickets[].requester.emailDomains[]` | array |  |
| `tickets[].requester.firstName` | string |  |
| `tickets[].requester.id` | number |  |
| `tickets[].requester.lastName` | object |  |
| `tickets[].requester.membersCount` | number |  |
| `tickets[].requester.name` | string |  |
| `tickets[].requester.picture` | object |  |
| `tickets[].requester.picture.thumb128` | string |  |
| `tickets[].requester.picture.thumb20` | string |  |
| `tickets[].requester.picture.thumb24` | string |  |
| `tickets[].requester.picture.thumb32` | string |  |
| `tickets[].requester.picture.thumb48` | string |  |
| `tickets[].requester.picture.thumb64` | string |  |
| `tickets[].requester.role` | string |  |
| `tickets[].requester.twoFactorAuthenticationEnabled` | boolean |  |
| `tickets[].requester.type` | string |  |
| `tickets[].snoozed` | boolean |  |
| `tickets[].snoozedUntil` | object |  |
| `tickets[].source` | object |  |
| `tickets[].source.web` | string |  |
| `tickets[].spam` | boolean |  |
| `tickets[].subject` | string |  |
| `tickets[].submitter` | object |  |
| `tickets[].submitter.agent` | boolean |  |
| `tickets[].submitter.canMembersAccessGroupTickets` | object |  |
| `tickets[].submitter.email` | string |  |
| `tickets[].submitter.emailDomains[]` | array |  |
| `tickets[].submitter.firstName` | string |  |
| `tickets[].submitter.id` | number |  |
| `tickets[].submitter.lastName` | object |  |
| `tickets[].submitter.membersCount` | number |  |
| `tickets[].submitter.name` | string |  |
| `tickets[].submitter.picture` | object |  |
| `tickets[].submitter.picture.thumb128` | string |  |
| `tickets[].submitter.picture.thumb20` | string |  |
| `tickets[].submitter.picture.thumb24` | string |  |
| `tickets[].submitter.picture.thumb32` | string |  |
| `tickets[].submitter.picture.thumb48` | string |  |
| `tickets[].submitter.picture.thumb64` | string |  |
| `tickets[].submitter.role` | string |  |
| `tickets[].submitter.twoFactorAuthenticationEnabled` | boolean |  |
| `tickets[].submitter.type` | string |  |
| `tickets[].summary` | string |  |
| `tickets[].trash` | boolean |  |
| `tickets[].unanswered` | boolean |  |
| `total` | number |  |
| `totalPages` | number |  |

## Native endpoint

Through the native SupportBee API, this operation is `GET /tickets` (base URL `https://{{credentials.company}}.supportbee.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-tickets.md) for the provider-specific parameters and requirements.

