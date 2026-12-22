# ProjectManager: Query Tasks

Finds tasks in ProjectManager.

```
POST https://connect.mindcloud.co/v2/universal/apps/projectManager/actions/query-tasks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ProjectManager `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/projectManager/actions/query-tasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/projectManager/actions/query-tasks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `top` | number | no | The number of records to return Example: `25`. |
| `skip` | number | no | Skips the given number of records and then returns $top records Example: `0`. |
| `filter` | string | no | Filter the expression according to oData queries Example: `name ne ''`. |
| `orderby` | string | no | Order collection by this field. Example: `createDate desc`. |
| `expand` | string | no | Include related data in the response Example: `tasks`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actualCost": 1,
      "actualDuration": 1,
      "actualEffort": 1,
      "actualFinishDate": "string",
      "actualResourceCost": 1,
      "actualStartDate": "string",
      "assignees": {
        "allocatedEffort": 1,
        "avatarUrl": "https://example.com",
        "color": "string",
        "description": "string",
        "email": "ava@example.com",
        "firstName": "Ava",
        "id": "string",
        "initials": "string",
        "isActive": true,
        "lastName": "Chen",
        "name": "Ava Chen",
        "shortName": "Ava Chen"
      },
      "color": "string",
      "createDate": "string",
      "description": "string",
      "fields": {
        "createdDate": "string",
        "id": "string",
        "modifiedDate": "string",
        "name": "Ava Chen",
        "shortId": "string",
        "task": {
          "id": "string",
          "name": "Ava Chen",
          "shortId": "string"
        },
        "type": "string",
        "value": "string"
      },
      "fieldValues": {
        "createdDate": "string",
        "id": "string",
        "modifiedDate": "string",
        "name": "Ava Chen",
        "shortId": "string",
        "task": {
          "id": "string",
          "name": "Ava Chen",
          "shortId": "string"
        },
        "type": "string",
        "value": "string"
      },
      "files": {
        "id": "string",
        "name": "Ava Chen",
        "url": "https://example.com"
      },
      "id": "string",
      "index": 1,
      "isLocked": true,
      "isMilestone": true,
      "isSummary": true,
      "level": 1,
      "modifyDate": "string",
      "name": "Ava Chen",
      "percentComplete": 1,
      "plannedCost": 1,
      "plannedDuration": 1,
      "plannedEffort": 1,
      "plannedFinishDate": "string",
      "plannedResourceCost": 1,
      "plannedStartDate": "string",
      "priorityId": 1,
      "project": {
        "id": "string",
        "name": "Ava Chen",
        "shortId": "string"
      },
      "projectId": "string",
      "shortId": "string",
      "status": {
        "id": "string",
        "isDone": true,
        "name": "Ava Chen",
        "order": 1,
        "projectId": "string"
      },
      "tags": {
        "color": "string",
        "id": "string",
        "name": "Ava Chen"
      },
      "theme": "string",
      "todos": {
        "complete": true,
        "createDate": "string",
        "id": "string",
        "modifyDate": "string",
        "text": "string"
      },
      "wbs": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actualCost` | number |  |
| `actualDuration` | number |  |
| `actualEffort` | number |  |
| `actualFinishDate` | string |  |
| `actualResourceCost` | number |  |
| `actualStartDate` | string |  |
| `assignees.allocatedEffort` | number |  |
| `assignees.avatarUrl` | string |  |
| `assignees.color` | string |  |
| `assignees.description` | string |  |
| `assignees.email` | string |  |
| `assignees.firstName` | string |  |
| `assignees.id` | string |  |
| `assignees.initials` | string |  |
| `assignees.isActive` | boolean |  |
| `assignees.lastName` | string |  |
| `assignees.name` | string |  |
| `assignees.shortName` | string |  |
| `color` | string |  |
| `createDate` | string |  |
| `description` | string |  |
| `fields.createdDate` | string |  |
| `fields.id` | string |  |
| `fields.modifiedDate` | string |  |
| `fields.name` | string |  |
| `fields.shortId` | string |  |
| `fields.task.id` | string |  |
| `fields.task.name` | string |  |
| `fields.task.shortId` | string |  |
| `fields.type` | string |  |
| `fields.value` | string |  |
| `fieldValues.createdDate` | string |  |
| `fieldValues.id` | string |  |
| `fieldValues.modifiedDate` | string |  |
| `fieldValues.name` | string |  |
| `fieldValues.shortId` | string |  |
| `fieldValues.task.id` | string |  |
| `fieldValues.task.name` | string |  |
| `fieldValues.task.shortId` | string |  |
| `fieldValues.type` | string |  |
| `fieldValues.value` | string |  |
| `files.id` | string |  |
| `files.name` | string |  |
| `files.url` | string |  |
| `id` | string |  |
| `index` | number |  |
| `isLocked` | boolean |  |
| `isMilestone` | boolean |  |
| `isSummary` | boolean |  |
| `level` | number |  |
| `modifyDate` | string |  |
| `name` | string |  |
| `percentComplete` | number |  |
| `plannedCost` | number |  |
| `plannedDuration` | number |  |
| `plannedEffort` | number |  |
| `plannedFinishDate` | string |  |
| `plannedResourceCost` | number |  |
| `plannedStartDate` | string |  |
| `priorityId` | number |  |
| `project.id` | string |  |
| `project.name` | string |  |
| `project.shortId` | string |  |
| `projectId` | string |  |
| `shortId` | string |  |
| `status.id` | string |  |
| `status.isDone` | boolean |  |
| `status.name` | string |  |
| `status.order` | number |  |
| `status.projectId` | string |  |
| `tags.color` | string |  |
| `tags.id` | string |  |
| `tags.name` | string |  |
| `theme` | string |  |
| `todos.complete` | boolean |  |
| `todos.createDate` | string |  |
| `todos.id` | string |  |
| `todos.modifyDate` | string |  |
| `todos.text` | string |  |
| `wbs` | string |  |

## Native endpoint

Through the native ProjectManager API, this operation is `GET /api/data/tasks` (base URL `https://api.projectmanager.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/query-tasks.md) for the provider-specific parameters and requirements.

