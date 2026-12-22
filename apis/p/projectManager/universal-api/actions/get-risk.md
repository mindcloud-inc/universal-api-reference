# ProjectManager: Get Risk

Retrieves a risk from ProjectManager.

```
POST https://connect.mindcloud.co/v2/universal/apps/projectManager/actions/get-risk/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ProjectManager `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/projectManager/actions/get-risk/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "riskId": "55555555-5555-5555-5555-555555555555"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/projectManager/actions/get-risk/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "riskId": "55555555-5555-5555-5555-555555555555"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `riskId` | string | yes | The id of the risk Example: `55555555-5555-5555-5555-555555555555`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assignments": {
        "projectId": "string",
        "resourceId": "string",
        "taskId": "string"
      },
      "commentsCount": 1,
      "createDate": "string",
      "discussionData": {
        "count": 1,
        "lastReadDate": "string",
        "lastUpdatedDate": "string"
      },
      "dueDate": "string",
      "fileData": {
        "count": 1,
        "lastReadDate": "string",
        "lastUpdatedDate": "string"
      },
      "filesCount": 1,
      "id": "string",
      "impact": 1,
      "likelihood": 1,
      "modifyDate": "string",
      "name": "Ava Chen",
      "notes": "string",
      "owner": {
        "avatarUrl": "https://example.com",
        "color": "string",
        "email": "ava@example.com",
        "firstName": "Ava",
        "id": "string",
        "initials": "string",
        "isActive": true,
        "lastName": "Chen"
      },
      "percentComplete": 1,
      "priority": 1,
      "project": {
        "id": "string",
        "name": "Ava Chen",
        "shortId": "string"
      },
      "projectId": "string",
      "recurring": true,
      "recurringParentTaskId": "string",
      "recurringSettings": {
        "endsAfter": 1,
        "endsOn": "string",
        "repeatEvery": 1,
        "repeatOn": [
          1
        ],
        "repeatOn2Level": 1,
        "type": 1
      },
      "resolution": "string",
      "responseId": 1,
      "riskTypeId": 1,
      "shortId": "string",
      "tags": {
        "color": "string",
        "id": "string",
        "name": "Ava Chen"
      },
      "taskTypeId": 1,
      "version": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assignments.projectId` | string |  |
| `assignments.resourceId` | string |  |
| `assignments.taskId` | string |  |
| `commentsCount` | number |  |
| `createDate` | string |  |
| `discussionData.count` | number |  |
| `discussionData.lastReadDate` | string |  |
| `discussionData.lastUpdatedDate` | string |  |
| `dueDate` | string |  |
| `fileData.count` | number |  |
| `fileData.lastReadDate` | string |  |
| `fileData.lastUpdatedDate` | string |  |
| `filesCount` | number |  |
| `id` | string |  |
| `impact` | number |  |
| `likelihood` | number |  |
| `modifyDate` | string |  |
| `name` | string |  |
| `notes` | string |  |
| `owner.avatarUrl` | string |  |
| `owner.color` | string |  |
| `owner.email` | string |  |
| `owner.firstName` | string |  |
| `owner.id` | string |  |
| `owner.initials` | string |  |
| `owner.isActive` | boolean |  |
| `owner.lastName` | string |  |
| `percentComplete` | number |  |
| `priority` | number |  |
| `project.id` | string |  |
| `project.name` | string |  |
| `project.shortId` | string |  |
| `projectId` | string |  |
| `recurring` | boolean |  |
| `recurringParentTaskId` | string |  |
| `recurringSettings.endsAfter` | number |  |
| `recurringSettings.endsOn` | string |  |
| `recurringSettings.repeatEvery` | number |  |
| `recurringSettings.repeatOn` | array<number> |  |
| `recurringSettings.repeatOn2Level` | number |  |
| `recurringSettings.type` | number |  |
| `resolution` | string |  |
| `responseId` | number |  |
| `riskTypeId` | number |  |
| `shortId` | string |  |
| `tags.color` | string |  |
| `tags.id` | string |  |
| `tags.name` | string |  |
| `taskTypeId` | number |  |
| `version` | number |  |

## Native endpoint

Through the native ProjectManager API, this operation is `GET /api/data/risks/:riskId` (base URL `https://api.projectmanager.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-risk.md) for the provider-specific parameters and requirements.

