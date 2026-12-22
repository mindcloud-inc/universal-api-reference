# Toggl Track: List Workspaces

Retrieves workspaces from Toggl Track.

```
POST https://connect.mindcloud.co/v2/universal/apps/togglTrack/actions/list-workspaces/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Toggl Track `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/togglTrack/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/togglTrack/actions/list-workspaces/run', {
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
      "activeProjectCount": 1,
      "admin": true,
      "apiToken": "string",
      "at": "string",
      "businessWs": true,
      "csvUpload": {},
      "defaultCurrency": "string",
      "defaultHourlyRate": {},
      "disableApprovals": true,
      "disableExpenses": true,
      "disableTimesheetView": true,
      "hideStartEndTimes": true,
      "icalEnabled": true,
      "icalUrl": "https://example.com",
      "id": 1,
      "lastModified": "string",
      "limitPublicProjectData": true,
      "logoUrl": "https://example.com",
      "name": "Ava Chen",
      "onlyAdminsMayCreateProjects": true,
      "onlyAdminsMayCreateTags": true,
      "onlyAdminsSeeTeamDashboard": true,
      "organizationId": 1,
      "premium": true,
      "projectsBillableByDefault": true,
      "projectsEnforceBillable": true,
      "projectsPrivateByDefault": true,
      "rateLastUpdated": {},
      "reportsCollapse": true,
      "role": "string",
      "rounding": 1,
      "roundingMinutes": 1,
      "serverDeletedAt": {},
      "subscription": {},
      "suspendedAt": {},
      "workingHoursInMinutes": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activeProjectCount` | number |  |
| `admin` | boolean |  |
| `apiToken` | string |  |
| `at` | string |  |
| `businessWs` | boolean |  |
| `csvUpload` | object |  |
| `defaultCurrency` | string |  |
| `defaultHourlyRate` | object |  |
| `disableApprovals` | boolean |  |
| `disableExpenses` | boolean |  |
| `disableTimesheetView` | boolean |  |
| `hideStartEndTimes` | boolean |  |
| `icalEnabled` | boolean |  |
| `icalUrl` | string |  |
| `id` | number |  |
| `lastModified` | string |  |
| `limitPublicProjectData` | boolean |  |
| `logoUrl` | string |  |
| `name` | string |  |
| `onlyAdminsMayCreateProjects` | boolean |  |
| `onlyAdminsMayCreateTags` | boolean |  |
| `onlyAdminsSeeTeamDashboard` | boolean |  |
| `organizationId` | number |  |
| `premium` | boolean |  |
| `projectsBillableByDefault` | boolean |  |
| `projectsEnforceBillable` | boolean |  |
| `projectsPrivateByDefault` | boolean |  |
| `rateLastUpdated` | object |  |
| `reportsCollapse` | boolean |  |
| `role` | string |  |
| `rounding` | number |  |
| `roundingMinutes` | number |  |
| `serverDeletedAt` | object |  |
| `subscription` | object |  |
| `suspendedAt` | object |  |
| `workingHoursInMinutes` | object |  |

## Native endpoint

Through the native Toggl Track API, this operation is `GET /api/v9/workspaces` (base URL `https://api.track.toggl.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-workspaces.md) for the provider-specific parameters and requirements.

