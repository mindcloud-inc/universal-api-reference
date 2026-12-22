# ProjectManager: Retrieve Me

Retrieves current user details from ProjectManager.

```
POST https://connect.mindcloud.co/v2/universal/apps/projectManager/actions/retrieve-me/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ProjectManager `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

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



## Response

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

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `emailAddress` | string |  |
| `fullName` | string |  |
| `id` | string |  |
| `isAccountAdministrator` | boolean |  |
| `isGlobalAdmin` | boolean |  |
| `links.project` | string |  |
| `links.workSpaceApi` | string |  |
| `location` | string |  |
| `permissions.approveTimesheet` | boolean |  |
| `permissions.createProject` | boolean |  |
| `permissions.editAccount` | boolean |  |
| `permissions.editAllProjects` | boolean |  |
| `permissions.editAllTimesheets` | boolean |  |
| `permissions.editCost` | boolean |  |
| `permissions.editHoliday` | boolean |  |
| `permissions.editIntegration` | boolean |  |
| `permissions.editProjectField` | boolean |  |
| `permissions.editRole` | boolean |  |
| `permissions.editUser` | boolean |  |
| `permissions.editUserField` | boolean |  |
| `permissions.exportProject` | boolean |  |
| `permissions.inviteUser` | boolean |  |
| `permissions.setUpBoardWorkflow` | boolean |  |
| `permissions.viewMyBoard` | boolean |  |
| `permissions.viewUser` | boolean |  |
| `roleName` | string |  |
| `workSpaceCountry` | string |  |
| `workSpaceCountryCode` | string |  |
| `workSpaceId` | string |  |
| `workSpaceIsActive` | boolean |  |
| `workSpaceName` | string |  |
| `workSpaceStatus` | string |  |

## Native endpoint

Through the native ProjectManager API, this operation is `GET /api/data/me` (base URL `https://api.projectmanager.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-me.md) for the provider-specific parameters and requirements.

