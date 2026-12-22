# Trackabi: List Time Entries

Retrieves time entries from Trackabi.

```
POST https://connect.mindcloud.co/v2/universal/apps/trackabi/actions/list-time-entries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Trackabi `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trackabi/actions/list-time-entries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trackabi/actions/list-time-entries/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `startDate` | date | no | The start date for filtering records in YYYY-MM-DD format. |
| `endDate` | date | no | The end date for filtering records in YYYY-MM-DD format. |
| `clientId` | number | no | Filter records by client ID. |
| `projectId` | number | no | Filter records by project ID. |
| `projectName` | string | no | Filter records by project name. |
| `email` | string | no | Filter records by member email. |
| `memberId` | number | no | Filter records by member ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "": [
        {
          "billable": "string",
          "client": {
            "id": 1,
            "logo": "string",
            "name": "Ava Chen",
            "shortName": "Ava Chen"
          },
          "dateLogged": "2026-05-07T12:00:00.000Z",
          "description": "string",
          "endTime": "string",
          "id": 1,
          "loggedTime": "string",
          "member": {
            "avatar": "string",
            "email": "ava@example.com",
            "firstName": "Ava",
            "id": 1,
            "lastName": "Chen"
          },
          "project": {
            "id": 1,
            "name": "Ava Chen",
            "shortName": "Ava Chen"
          },
          "startTime": "string",
          "task": {
            "id": 1,
            "name": "Ava Chen",
            "parentTaskId": 1
          },
          "timerStartedAt": "string",
          "timeType": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `[].billable` | string |  |
| `[].client.id` | number |  |
| `[].client.logo` | string |  |
| `[].client.name` | string |  |
| `[].client.shortName` | string |  |
| `[].dateLogged` | date |  |
| `[].description` | string |  |
| `[].endTime` | string |  |
| `[].id` | number |  |
| `[].loggedTime` | string |  |
| `[].member.avatar` | string |  |
| `[].member.email` | string |  |
| `[].member.firstName` | string |  |
| `[].member.id` | number |  |
| `[].member.lastName` | string |  |
| `[].project.id` | number |  |
| `[].project.name` | string |  |
| `[].project.shortName` | string |  |
| `[].startTime` | string |  |
| `[].task.id` | number |  |
| `[].task.name` | string |  |
| `[].task.parentTaskId` | number |  |
| `[].timerStartedAt` | string |  |
| `[].timeType` | string |  |

## Native endpoint

Through the native Trackabi API, this operation is `GET /api/v1/time-entries` (base URL `https://api.trackabi.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-time-entries.md) for the provider-specific parameters and requirements.

