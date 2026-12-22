# Clockify: List Workspace Users

Lists all workspace users in Clockify.

```
POST https://connect.mindcloud.co/v2/universal/apps/clockify/actions/list-workspace-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clockify `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clockify/actions/list-workspace-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clockify/actions/list-workspace-users/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": "string"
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
| `workspaceId` | list<string> | yes | Workspace identifier from Clockify. |
| `name` | string | no | Filter users by name. |
| `email` | string | no | Filter users by email. |
| `status` | list<string> | no | Filter users by status. One of: `ACTIVE`, `ALL`, `DECLINED`, `INACTIVE`, `PENDING`. |
| `accountStatuses` | list<string> | no | If provided, returns users filtered by account status. One of: `ACTIVE`, `DELETED`, `LIMITED`, `LIMITED_DELETED`, `NOT_REGISTERED`, `PENDING_EMAIL_VERIFICATION`. Accepts multiple values in one string, delimited by `,`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | no | If provided, returns users that have access to the specified project. |
| `memberships` | list<string> | no | Include users along with workspaces, groups, or projects they have access to. One of: `ALL`, `NONE`, `PROJECT`, `USERGROUP`, `WORKSPACE`. |
| `includeRoles` | boolean | no | Include role information in response. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activeWorkspace": "string",
      "defaultWorkspace": "string",
      "email": "ava@example.com",
      "id": "string",
      "name": "Ava Chen",
      "profilePicture": "string",
      "settings": {
        "alerts": true,
        "approval": true,
        "collapseAllProjectLists": true,
        "dashboardPinToTop": true,
        "dashboardSelection": "string",
        "dashboardViewType": "string",
        "dateFormat": "string",
        "groupSimilarEntriesDisabled": true,
        "invoiceReminders": true,
        "isCompactViewOn": true,
        "lang": "string",
        "longRunning": true,
        "multiFactorEnabled": true,
        "myStartOfDay": "string",
        "onboarding": true,
        "projectListCollapse": 1,
        "projectPickerTaskFilter": true,
        "pto": true,
        "reminders": true,
        "scheduledReports": true,
        "scheduling": true,
        "sendNewsletter": true,
        "showOnlyWorkingDays": true,
        "summaryReportSettings": {
          "group": "string",
          "subgroup": "string"
        },
        "theme": "string",
        "timeFormat": "string",
        "timeTrackingManual": true,
        "timeZone": "string",
        "weeklyUpdates": true,
        "weekStart": "string"
      },
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activeWorkspace` | string |  |
| `defaultWorkspace` | string |  |
| `email` | string |  |
| `id` | string |  |
| `name` | string |  |
| `profilePicture` | string |  |
| `settings.alerts` | boolean |  |
| `settings.approval` | boolean |  |
| `settings.collapseAllProjectLists` | boolean |  |
| `settings.dashboardPinToTop` | boolean |  |
| `settings.dashboardSelection` | string |  |
| `settings.dashboardViewType` | string |  |
| `settings.dateFormat` | string |  |
| `settings.groupSimilarEntriesDisabled` | boolean |  |
| `settings.invoiceReminders` | boolean |  |
| `settings.isCompactViewOn` | boolean |  |
| `settings.lang` | string |  |
| `settings.longRunning` | boolean |  |
| `settings.multiFactorEnabled` | boolean |  |
| `settings.myStartOfDay` | string |  |
| `settings.onboarding` | boolean |  |
| `settings.projectListCollapse` | number |  |
| `settings.projectPickerTaskFilter` | boolean |  |
| `settings.pto` | boolean |  |
| `settings.reminders` | boolean |  |
| `settings.scheduledReports` | boolean |  |
| `settings.scheduling` | boolean |  |
| `settings.sendNewsletter` | boolean |  |
| `settings.showOnlyWorkingDays` | boolean |  |
| `settings.summaryReportSettings.group` | string |  |
| `settings.summaryReportSettings.subgroup` | string |  |
| `settings.theme` | string |  |
| `settings.timeFormat` | string |  |
| `settings.timeTrackingManual` | boolean |  |
| `settings.timeZone` | string |  |
| `settings.weeklyUpdates` | boolean |  |
| `settings.weekStart` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Clockify API, this operation is `GET workspaces/:workspaceId/users` (base URL `https://api.clockify.me/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-workspace-users.md) for the provider-specific parameters and requirements.

