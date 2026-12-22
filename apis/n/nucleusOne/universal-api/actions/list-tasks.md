# Nucleus One: List Tasks

Retrieves tasks from a Nucleus One project.

```
POST https://connect.mindcloud.co/v2/universal/apps/nucleusOne/actions/list-tasks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nucleus One `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nucleusOne/actions/list-tasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": "Enter organizationId",
    "projectId": "Enter projectId"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nucleusOne/actions/list-tasks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationId": "Enter organizationId",
      "projectId": "Enter projectId"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizationId` | string | yes | ID of the organization Example: `Enter organizationId`. |
| `projectId` | string | yes | ID of the project Example: `Enter projectId`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cursor` | string | no | Pagination cursor. Leave empty to get the first page of results. Example: `Paste a cursor from a previous response`. |
| `filter` | string | no | Filter criteria for tasks Example: `Enter filter`. |
| `activeOnly` | boolean | no | Include only active tasks Example: `Enter activeOnly`. |
| `completedOnly` | boolean | no | Include only completed tasks Example: `Enter completedOnly`. |
| `deniedOnly` | boolean | no | Include only denied tasks Example: `Enter deniedOnly`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "$schema": "string",
      "AssetItemTagAssetItemIDs": [
        "string"
      ],
      "AssetItemTags": [
        {}
      ],
      "AssignmentUserEmail": "ava@example.com",
      "AssignmentUserName": "Ava Chen",
      "AssignmentUserNameLower": "Ava Chen",
      "CompletedByUserEmail": "ava@example.com",
      "CompletedByUserID": "string",
      "CompletedByUserName": "Ava Chen",
      "CompletedOn": "2026-05-07T12:00:00.000Z",
      "CreatedByUserEmail": "ava@example.com",
      "CreatedByUserID": "string",
      "CreatedByUserName": "Ava Chen",
      "CreatedOn": "2026-05-07T12:00:00.000Z",
      "Description": "string",
      "DescriptionHtml": "string",
      "DescriptionRichTextJson": "string",
      "DueOn": "2026-05-07T12:00:00.000Z",
      "DueOnModifiedOn": "2026-05-07T12:00:00.000Z",
      "DurationInterval": "string",
      "DurationMultiplier": 1,
      "ID": "string",
      "ModifiedByUserEmail": "ava@example.com",
      "ModifiedByUserID": "string",
      "ModifiedByUserName": "Ava Chen",
      "ModifiedOn": "2026-05-07T12:00:00.000Z",
      "Name": "Ava Chen",
      "NameLower": "Ava Chen",
      "OrganizationID": "string",
      "ParentTaskID": "string",
      "PrimaryDocument": {},
      "Priority": 1,
      "ProcessElementID": "string",
      "ProcessElementName": "Ava Chen",
      "ProcessElementNameLower": "Ava Chen",
      "ProcessID": "string",
      "ProcessName": "Ava Chen",
      "ProcessNameLower": "Ava Chen",
      "ProjectAccess": {},
      "ProjectID": "string",
      "ProjectName": "Ava Chen",
      "Reminder_1_Day": "2026-05-07T12:00:00.000Z",
      "Reminder_3_Day": "2026-05-07T12:00:00.000Z",
      "Reminder_7_Day": "2026-05-07T12:00:00.000Z",
      "Result": "string",
      "Revision": 1,
      "Stakeholders": [
        {}
      ],
      "SubTasks": [
        {}
      ],
      "Tags": [
        "string"
      ],
      "TaskMilestoneID": "string",
      "TaskMilestoneName": "Ava Chen",
      "TaskMilestoneNameLower": "Ava Chen",
      "TaskStateID": "string",
      "TaskStateName": "Ava Chen",
      "TaskStateNameLower": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `$schema` | string |  |
| `AssetItemTagAssetItemIDs` | array<string> |  |
| `AssetItemTags` | array<object> |  |
| `AssignmentUserEmail` | string |  |
| `AssignmentUserName` | string |  |
| `AssignmentUserNameLower` | string |  |
| `CompletedByUserEmail` | string |  |
| `CompletedByUserID` | string |  |
| `CompletedByUserName` | string |  |
| `CompletedOn` | date |  |
| `CreatedByUserEmail` | string |  |
| `CreatedByUserID` | string |  |
| `CreatedByUserName` | string |  |
| `CreatedOn` | date |  |
| `Description` | string |  |
| `DescriptionHtml` | string |  |
| `DescriptionRichTextJson` | string |  |
| `DueOn` | date |  |
| `DueOnModifiedOn` | date |  |
| `DurationInterval` | string |  |
| `DurationMultiplier` | number |  |
| `ID` | string |  |
| `ModifiedByUserEmail` | string |  |
| `ModifiedByUserID` | string |  |
| `ModifiedByUserName` | string |  |
| `ModifiedOn` | date |  |
| `Name` | string |  |
| `NameLower` | string |  |
| `OrganizationID` | string |  |
| `ParentTaskID` | string |  |
| `PrimaryDocument` | object |  |
| `Priority` | number |  |
| `ProcessElementID` | string |  |
| `ProcessElementName` | string |  |
| `ProcessElementNameLower` | string |  |
| `ProcessID` | string |  |
| `ProcessName` | string |  |
| `ProcessNameLower` | string |  |
| `ProjectAccess` | object |  |
| `ProjectID` | string |  |
| `ProjectName` | string |  |
| `Reminder_1_Day` | date |  |
| `Reminder_3_Day` | date |  |
| `Reminder_7_Day` | date |  |
| `Result` | string |  |
| `Revision` | number |  |
| `Stakeholders` | array<object> |  |
| `SubTasks` | array<object> |  |
| `Tags` | array<string> |  |
| `TaskMilestoneID` | string |  |
| `TaskMilestoneName` | string |  |
| `TaskMilestoneNameLower` | string |  |
| `TaskStateID` | string |  |
| `TaskStateName` | string |  |
| `TaskStateNameLower` | string |  |

## Native endpoint

Through the native Nucleus One API, this operation is `GET /organizations/:organizationId/projects/:projectId/tasks` (base URL `https://client-api.nucleus.one/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-tasks.md) for the provider-specific parameters and requirements.

