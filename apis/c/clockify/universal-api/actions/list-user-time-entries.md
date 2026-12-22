# Clockify: List User Time Entries

Lists a user's time entries in Clockify.

```
POST https://connect.mindcloud.co/v2/universal/apps/clockify/actions/list-user-time-entries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clockify `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clockify/actions/list-user-time-entries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "string",
    "userId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clockify/actions/list-user-time-entries/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": "string",
      "userId": "string"
    },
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
| `workspaceId` | list<string> | yes |  |
| `userId` | string | yes |  |
| `description` | string | no |  |
| `start` | string | no |  |
| `end` | string | no |  |
| `project` | string | no |  |
| `task` | string | no |  |
| `tags[]` | array<string> | no |  |
| `projectRequired` | boolean | no |  |
| `taskRequired` | boolean | no |  |
| `hydrated` | boolean | no |  |
| `inProgress` | boolean | no |  |
| `getWeekBefore` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "billable": true,
      "description": "string",
      "id": "string",
      "projectId": "string",
      "tagIds": [
        "string"
      ],
      "taskId": "string",
      "timeInterval": {},
      "userId": "string",
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billable` | boolean |  |
| `description` | string |  |
| `id` | string |  |
| `projectId` | string |  |
| `tagIds` | array<string> |  |
| `taskId` | string |  |
| `timeInterval` | object |  |
| `userId` | string |  |
| `workspaceId` | string |  |

## Native endpoint

Through the native Clockify API, this operation is `GET workspaces/:workspaceId/user/:userId/time-entries` (base URL `https://api.clockify.me/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-user-time-entries.md) for the provider-specific parameters and requirements.

