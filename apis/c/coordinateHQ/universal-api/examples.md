# CoordinateHQ Universal API Examples

These examples use the MindCloud API key and CoordinateHQ connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Download Task File



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coordinateHQ/actions/download-task-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "project_id": "string",
    "task_id": "string",
    "file_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coordinateHQ/actions/download-task-file/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "project_id": "string",
      "task_id": "string",
      "file_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [
    {
      "customers": [
        {
          "customerId": "string",
          "customerName": "Ava Chen"
        }
      ],
      "entityType": "string",
      "entityUrl": "https://example.com",
      "externalObjectId": {},
      "groupId": "string",
      "lastModifiedDt": "string",
      "projectExternalObjectId": {},
      "projectId": "string",
      "projectName": "Ava Chen",
      "taskAssigneeStakeholderEmailAddress": {},
      "taskAssigneeStakeholderFullName": {},
      "taskAssigneeStakeholderId": {},
      "taskCompletedByEmail": {},
      "taskCompletedByName": {},
      "taskCompletedDt": {},
      "taskDescription": {},
      "taskDueDate": "string",
      "taskGroupTitle": "string",
      "taskId": "string",
      "taskInternal": {},
      "taskStartDate": {},
      "taskStatusCurrent": {},
      "taskStatusCurrentDt": {},
      "taskTitle": "string",
      "vendorId": "string"
    }
  ],
  "meta": {}
}
```

See the full [Download Task File action reference](actions/download-task-file.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/coordinateHQ/latest/actions/download-task-file).

## Add Organization Stakeholder



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coordinateHQ/actions/add-organization-stakeholder/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coordinateHQ/actions/add-organization-stakeholder/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationId": "string"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [
    {
      "entityType": "string",
      "externalObjectId": {},
      "lastModifiedDt": "string",
      "stakeholderEmailAddress": "ava@example.com",
      "stakeholderFullName": {},
      "stakeholderId": "string",
      "stakeholderPhone": {},
      "stakeholderProjectId": "string",
      "stakeholderRelatedOrgId": "string",
      "stakeholderTitle": {},
      "vendorId": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add Organization Stakeholder action reference](actions/add-organization-stakeholder.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/coordinateHQ/latest/actions/add-organization-stakeholder).
