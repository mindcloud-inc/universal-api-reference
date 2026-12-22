# Toggl Track: Search Detailed Report

Finds detailed report time entries in Toggl Track.

```
POST https://connect.mindcloud.co/v2/universal/apps/togglTrack/actions/search-detailed-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Toggl Track `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/togglTrack/actions/search-detailed-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": 1,
    "startDate": "string",
    "endDate": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/togglTrack/actions/search-detailed-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": 1,
      "startDate": "string",
      "endDate": "string"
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
| `startDate` | string | yes |  |
| `endDate` | string | yes |  |
| `pageSize` | number | no |  |
| `orderBy` | string | no |  |
| `orderDir` | string | no |  |
| `description` | string | no |  |
| `billable` | boolean | no |  |
| `grouped` | boolean | no |  |
| `hideAmounts` | boolean | no |  |
| `enrichResponse` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "billable": true,
      "billableAmountInCents": {},
      "currency": "string",
      "description": "string",
      "hourlyRateInCents": {},
      "projectId": {},
      "rowNumber": 1,
      "taskId": {},
      "timeEntries": [
        {
          "at": "string",
          "atTz": "string",
          "id": 1,
          "seconds": 1,
          "start": "string",
          "stop": "string"
        }
      ],
      "togglAccountsId": "string",
      "userId": 1,
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billable` | boolean |  |
| `billableAmountInCents` | object |  |
| `currency` | string |  |
| `description` | string |  |
| `hourlyRateInCents` | object |  |
| `projectId` | object |  |
| `rowNumber` | number |  |
| `taskId` | object |  |
| `timeEntries[].at` | string |  |
| `timeEntries[].atTz` | string |  |
| `timeEntries[].id` | number |  |
| `timeEntries[].seconds` | number |  |
| `timeEntries[].start` | string |  |
| `timeEntries[].stop` | string |  |
| `togglAccountsId` | string |  |
| `userId` | number |  |
| `username` | string |  |

## Native endpoint

Through the native Toggl Track API, this operation is `POST /reports/api/v3/workspace/:workspace_id/search/time_entries` (base URL `https://api.track.toggl.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-detailed-report.md) for the provider-specific parameters and requirements.

