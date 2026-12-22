# ProjectManager Universal API Examples

These examples use the MindCloud API key and ProjectManager connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Retrieve Me

Retrieves current user details from ProjectManager.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/projectManager/actions/retrieve-me/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/projectManager/actions/retrieve-me/run', {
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

Example response:

```json
{
  "success": true,
  "data": [
    {
      "emailAddress": "ava@example.com",
      "fullName": "Ava Chen",
      "id": "string",
      "isAccountAdministrator": true,
      "isGlobalAdmin": true,
      "links": {
        "project": "https://example.com",
        "workSpaceApi": "https://example.com"
      },
      "location": "string",
      "permissions": {
        "approveTimesheet": true,
        "createProject": true,
        "editAccount": true,
        "editAllProjects": true,
        "editAllTimesheets": true,
        "editCost": true,
        "editHoliday": true,
        "editIntegration": true,
        "editProjectField": true,
        "editRole": true,
        "editUser": true,
        "editUserField": true,
        "exportProject": true,
        "inviteUser": true,
        "setUpBoardWorkflow": true,
        "viewMyBoard": true,
        "viewUser": true
      },
      "roleName": "Ava Chen",
      "workSpaceCountry": "string",
      "workSpaceCountryCode": "string",
      "workSpaceId": "string",
      "workSpaceIsActive": true,
      "workSpaceName": "Ava Chen",
      "workSpaceStatus": "string"
    }
  ],
  "meta": {}
}
```

See the full [Retrieve Me action reference](actions/retrieve-me.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/projectManager/latest/actions/retrieve-me).

## Add TaskTag to Task

Adds a task tag to a task in ProjectManager.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/projectManager/actions/add-task-tag-to-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskId": "22222222-2222-2222-2222-222222222222",
    "value[]": "sample"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/projectManager/actions/add-task-tag-to-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taskId": "22222222-2222-2222-2222-222222222222",
      "value[]": "sample",
      "value[]": "sample",
      "value[]": "sample",
      "value[]": "sample"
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
      "changeSetId": "string",
      "id": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add TaskTag to Task action reference](actions/add-task-tag-to-task.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/projectManager/latest/actions/add-task-tag-to-task).
