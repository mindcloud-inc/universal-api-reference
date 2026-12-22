# Hubflo: List Tasks

Retrieves all task records from Hubflo.

```
POST https://connect.mindcloud.co/v2/universal/apps/hubflo/actions/list-tasks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hubflo `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hubflo/actions/list-tasks/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hubflo/actions/list-tasks/run', {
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
| `page` | number | no |  |
| `perPage` | number | no |  |
| `overdue` | boolean | no |  |
| `projectId` | string | no |  |
| `contactId` | string | no |  |
| `assigneeId` | string | no |  |
| `creatorType` | string | no |  |
| `completed` | boolean | no |  |
| `parentId` | string | no |  |
| `clickupId` | string | no |  |
| `mondayId` | string | no |  |
| `tag` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "clickup_id": "string",
      "completed": true,
      "contact_id": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "creator_id": "string",
      "creator_type": "string",
      "description": "string",
      "end_time": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "kind": "string",
      "monday_id": "string",
      "name": "Ava Chen",
      "parent_task_id": "string",
      "project_id": "string",
      "project_section_id": "string",
      "slug": "string",
      "start_time": "string",
      "tags": [
        "string"
      ],
      "visible_by_contact": true,
      "workspace_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clickup_id` | string |  |
| `completed` | boolean |  |
| `contact_id` | string |  |
| `created_at` | date |  |
| `creator_id` | string |  |
| `creator_type` | string |  |
| `description` | string |  |
| `end_time` | date |  |
| `id` | string |  |
| `kind` | string |  |
| `monday_id` | string |  |
| `name` | string |  |
| `parent_task_id` | string |  |
| `project_id` | string |  |
| `project_section_id` | string |  |
| `slug` | string |  |
| `start_time` | string |  |
| `tags` | array<string> |  |
| `visible_by_contact` | boolean |  |
| `workspace_id` | string |  |

## Native endpoint

Through the native Hubflo API, this operation is `GET /tasks` (base URL `https://app.hubflo.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-tasks.md) for the provider-specific parameters and requirements.

