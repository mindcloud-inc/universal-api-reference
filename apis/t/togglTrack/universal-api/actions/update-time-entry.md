# Toggl Track: Update Time Entry

Updates an existing time entry in Toggl Track.

```
POST https://connect.mindcloud.co/v2/universal/apps/togglTrack/actions/update-time-entry/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Toggl Track `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/togglTrack/actions/update-time-entry/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": 1,
    "timeEntryId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/togglTrack/actions/update-time-entry/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": 1,
      "timeEntryId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workspaceId` | list<number> | yes |  |
| `timeEntryId` | list<number> | yes |  |
| `description` | string | no |  |
| `start` | date | no |  |
| `stop` | date | no |  |
| `duration` | number | no |  |
| `projectId` | list<number> | no |  |
| `taskId` | list<number> | no |  |
| `billable` | boolean | no |  |
| `createdWith` | string | no |  |
| `startDate` | date | no |  |
| `meta` | boolean | no |  |
| `includeSharing` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "at": "string",
      "billable": true,
      "description": "string",
      "duration": 1,
      "duronly": true,
      "id": 1,
      "pid": 1,
      "projectId": 1,
      "serverDeletedAt": {},
      "start": "string",
      "stop": "string",
      "taskId": {},
      "uid": 1,
      "userId": 1,
      "wid": 1,
      "workspaceId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `at` | string |  |
| `billable` | boolean |  |
| `description` | string |  |
| `duration` | number |  |
| `duronly` | boolean |  |
| `id` | number |  |
| `pid` | number |  |
| `projectId` | number |  |
| `serverDeletedAt` | object |  |
| `start` | string |  |
| `stop` | string |  |
| `taskId` | object |  |
| `uid` | number |  |
| `userId` | number |  |
| `wid` | number |  |
| `workspaceId` | number |  |

## Native endpoint

Through the native Toggl Track API, this operation is `PUT /api/v9/workspaces/:workspace_id/time_entries/:time_entry_id` (base URL `https://api.track.toggl.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-time-entry.md) for the provider-specific parameters and requirements.

