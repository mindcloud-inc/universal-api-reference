# BugHerd: Show Project

Retrieves a project from BugHerd.

```
POST https://connect.mindcloud.co/v2/universal/apps/bugHerd/actions/show-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BugHerd `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bugHerd/actions/show-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "project_id": "511891"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bugHerd/actions/show-project/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "project_id": "511891"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | number | yes | Example: `511891`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "allowGuestsChangeTaskStatus": true,
      "allowProjectOwnerNotifications": true,
      "allowProjectSummaryEmail": true,
      "allowTaskDoneEmail": true,
      "apiKey": "string",
      "assignGuests": true,
      "changeGuestDefaultColumn": true,
      "columns": [
        {
          "createdAt": "2026-05-07T12:00:00.000Z",
          "id": 1,
          "name": "Ava Chen",
          "projectId": 1,
          "tasksCount": 1,
          "updatedAt": "2026-05-07T12:00:00.000Z"
        }
      ],
      "devurl": "https://example.com",
      "guests": [
        {
          "avatarUrl": "https://example.com",
          "displayName": "Ava Chen",
          "email": "ava@example.com",
          "id": 1
        }
      ],
      "guestsSeeGuests": true,
      "id": 1,
      "isActive": true,
      "isPublic": true,
      "members": [
        {
          "avatarUrl": "https://example.com",
          "displayName": "Ava Chen",
          "email": "ava@example.com",
          "id": 1
        }
      ],
      "name": "Ava Chen",
      "ownerName": "Ava Chen",
      "sites": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allowGuestsChangeTaskStatus` | boolean |  |
| `allowProjectOwnerNotifications` | boolean |  |
| `allowProjectSummaryEmail` | boolean |  |
| `allowTaskDoneEmail` | boolean |  |
| `apiKey` | string |  |
| `assignGuests` | boolean |  |
| `changeGuestDefaultColumn` | boolean |  |
| `columns[].createdAt` | date |  |
| `columns[].id` | number |  |
| `columns[].name` | string |  |
| `columns[].projectId` | number |  |
| `columns[].tasksCount` | number |  |
| `columns[].updatedAt` | date |  |
| `devurl` | string |  |
| `guests[].avatarUrl` | string |  |
| `guests[].displayName` | string |  |
| `guests[].email` | string |  |
| `guests[].id` | number |  |
| `guestsSeeGuests` | boolean |  |
| `id` | number |  |
| `isActive` | boolean |  |
| `isPublic` | boolean |  |
| `members[].avatarUrl` | string |  |
| `members[].displayName` | string |  |
| `members[].email` | string |  |
| `members[].id` | number |  |
| `name` | string |  |
| `ownerName` | string |  |
| `sites[]` | string |  |

## Native endpoint

Through the native BugHerd API, this operation is `GET projects/:project_id.json` (base URL `https://www.bugherd.com/api_v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/show-project.md) for the provider-specific parameters and requirements.

