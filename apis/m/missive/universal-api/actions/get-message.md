# Missive: Get Message

Retrieves a message from your Missive workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/missive/actions/get-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Missive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/missive/actions/get-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/missive/actions/get-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Message ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "author": {},
      "body": "string",
      "conversation": {
        "appUrl": "https://example.com",
        "assigneeEmails": "ava@example.com",
        "assigneeNames": "Ava Chen",
        "attachmentsCount": 1,
        "authors": [
          {
            "name": "Ava Chen"
          }
        ],
        "closedAt": {},
        "color": {},
        "completedTasksCount": 1,
        "createdAt": 1,
        "draftsCount": 1,
        "externalAuthors": [
          {
            "name": "Ava Chen"
          }
        ],
        "id": "string",
        "latestMessageSubject": "string",
        "messagesCount": 1,
        "organization": {
          "id": "string",
          "name": "Ava Chen"
        },
        "sendLaterMessagesCount": 1,
        "sharedLabelNames": "Ava Chen",
        "subject": {},
        "tasksCount": 1,
        "team": {
          "id": "string",
          "name": "Ava Chen",
          "observers": [
            "string"
          ],
          "organization": "string"
        },
        "users": [
          {
            "archived": true,
            "assigned": true,
            "closed": true,
            "email": "ava@example.com",
            "flagged": true,
            "id": "string",
            "junked": true,
            "name": "Ava Chen",
            "snoozed": true,
            "trashed": true,
            "unassigned": true
          }
        ],
        "webUrl": "https://example.com"
      },
      "createdAt": 1,
      "deliveredAt": 1,
      "externalId": {},
      "fromField": {
        "id": "string",
        "name": "Ava Chen",
        "username": "Ava Chen"
      },
      "id": "string",
      "preview": "string",
      "toFields": [
        {
          "id": "string",
          "name": "Ava Chen",
          "username": "Ava Chen"
        }
      ],
      "type": "string",
      "updatedAt": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `author` | object |  |
| `body` | string |  |
| `conversation.appUrl` | string |  |
| `conversation.assigneeEmails` | string |  |
| `conversation.assigneeNames` | string |  |
| `conversation.attachmentsCount` | number |  |
| `conversation.authors[].name` | string |  |
| `conversation.closedAt` | object |  |
| `conversation.color` | object |  |
| `conversation.completedTasksCount` | number |  |
| `conversation.createdAt` | number |  |
| `conversation.draftsCount` | number |  |
| `conversation.externalAuthors[].name` | string |  |
| `conversation.id` | string |  |
| `conversation.latestMessageSubject` | string |  |
| `conversation.messagesCount` | number |  |
| `conversation.organization.id` | string |  |
| `conversation.organization.name` | string |  |
| `conversation.sendLaterMessagesCount` | number |  |
| `conversation.sharedLabelNames` | string |  |
| `conversation.subject` | object |  |
| `conversation.tasksCount` | number |  |
| `conversation.team.id` | string |  |
| `conversation.team.name` | string |  |
| `conversation.team.observers[]` | string |  |
| `conversation.team.organization` | string |  |
| `conversation.users[].archived` | boolean |  |
| `conversation.users[].assigned` | boolean |  |
| `conversation.users[].closed` | boolean |  |
| `conversation.users[].email` | string |  |
| `conversation.users[].flagged` | boolean |  |
| `conversation.users[].id` | string |  |
| `conversation.users[].junked` | boolean |  |
| `conversation.users[].name` | string |  |
| `conversation.users[].snoozed` | boolean |  |
| `conversation.users[].trashed` | boolean |  |
| `conversation.users[].unassigned` | boolean |  |
| `conversation.webUrl` | string |  |
| `createdAt` | number |  |
| `deliveredAt` | number |  |
| `externalId` | object |  |
| `fromField.id` | string |  |
| `fromField.name` | string |  |
| `fromField.username` | string |  |
| `id` | string |  |
| `preview` | string |  |
| `toFields[].id` | string |  |
| `toFields[].name` | string |  |
| `toFields[].username` | string |  |
| `type` | string |  |
| `updatedAt` | number |  |

## Native endpoint

Through the native Missive API, this operation is `GET /messages/:id` (base URL `https://public.missiveapp.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-message.md) for the provider-specific parameters and requirements.

