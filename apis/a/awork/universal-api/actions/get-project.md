# Awork: Get Project

Retrieves a project from Awork.

```
POST https://connect.mindcloud.co/v2/universal/apps/awork/actions/get-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Awork `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/awork/actions/get-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/awork/actions/get-project/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | The id of the project. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdBy": "string",
      "createdOn": "2026-05-07T12:00:00.000Z",
      "deductNonBillableHours": true,
      "description": "string",
      "dueDate": "2026-05-07T12:00:00.000Z",
      "hasImage": true,
      "id": "string",
      "isBillableByDefault": true,
      "isExternal": true,
      "isMultiAssignmentAllowed": true,
      "isPrivate": true,
      "isRetainer": true,
      "members": [
        {
          "firstName": "Ava",
          "hasImage": true,
          "id": "string",
          "isDeactivated": true,
          "isExternal": true,
          "isResponsible": true,
          "lastName": "Chen",
          "projectRoleId": "string",
          "projectRoleName": "Ava Chen",
          "userId": "string"
        }
      ],
      "name": "Ava Chen",
      "plannedDuration": 1,
      "projectKey": "string",
      "projectStatus": {
        "id": "string",
        "isArchived": true,
        "isExternal": true,
        "name": "Ava Chen",
        "type": "string",
        "typeOrder": 1
      },
      "projectStatusId": "string",
      "resourceVersion": 1,
      "startDate": "2026-05-07T12:00:00.000Z",
      "tasksCount": 1,
      "tasksDoneCount": 1,
      "timeBudget": 1,
      "totalPlannedDurationWithHierarchy": 1,
      "trackedDuration": 1,
      "updatedBy": "string",
      "updatedOn": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdBy` | string |  |
| `createdOn` | date |  |
| `deductNonBillableHours` | boolean |  |
| `description` | string |  |
| `dueDate` | date |  |
| `hasImage` | boolean |  |
| `id` | string |  |
| `isBillableByDefault` | boolean |  |
| `isExternal` | boolean |  |
| `isMultiAssignmentAllowed` | boolean |  |
| `isPrivate` | boolean |  |
| `isRetainer` | boolean |  |
| `members[].firstName` | string |  |
| `members[].hasImage` | boolean |  |
| `members[].id` | string |  |
| `members[].isDeactivated` | boolean |  |
| `members[].isExternal` | boolean |  |
| `members[].isResponsible` | boolean |  |
| `members[].lastName` | string |  |
| `members[].projectRoleId` | string |  |
| `members[].projectRoleName` | string |  |
| `members[].userId` | string |  |
| `name` | string |  |
| `plannedDuration` | number |  |
| `projectKey` | string |  |
| `projectStatus.id` | string |  |
| `projectStatus.isArchived` | boolean |  |
| `projectStatus.isExternal` | boolean |  |
| `projectStatus.name` | string |  |
| `projectStatus.type` | string |  |
| `projectStatus.typeOrder` | number |  |
| `projectStatusId` | string |  |
| `resourceVersion` | number |  |
| `startDate` | date |  |
| `tasksCount` | number |  |
| `tasksDoneCount` | number |  |
| `timeBudget` | number |  |
| `totalPlannedDurationWithHierarchy` | number |  |
| `trackedDuration` | number |  |
| `updatedBy` | string |  |
| `updatedOn` | date |  |

## Native endpoint

Through the native Awork API, this operation is `GET /projects/:projectId` (base URL `https://api.awork.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project.md) for the provider-specific parameters and requirements.

