# Clockify: Change Time Off Request Status

Updates a time off request status in Clockify.

```
POST https://connect.mindcloud.co/v2/universal/apps/clockify/actions/change-time-off-request-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clockify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clockify/actions/change-time-off-request-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "string",
    "policyId": "string",
    "requestId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clockify/actions/change-time-off-request-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": "string",
      "policyId": "string",
      "requestId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workspaceId` | list<string> | yes |  |
| `policyId` | string<string> | yes |  |
| `requestId` | string<string> | yes |  |
| `note` | string | no | Example: `Sample note`. |
| `status` | list<string> | no | One of: `APPROVED`, `REJECTED`. Example: `ACTIVE`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "balanceDiff": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "note": "string",
      "policyId": "string",
      "status": {
        "changedAt": "2026-05-07T12:00:00.000Z",
        "changedByUserId": "string",
        "changedByUserName": "Ava Chen",
        "changedForUserName": "Ava Chen",
        "note": "string",
        "statusType": "string"
      },
      "timeOffPeriod": {
        "halfDay": true,
        "halfDayHours": {
          "end": "2026-05-07T12:00:00.000Z",
          "start": "2026-05-07T12:00:00.000Z"
        },
        "halfDayPeriod": "string",
        "period": {
          "end": "2026-05-07T12:00:00.000Z",
          "start": "2026-05-07T12:00:00.000Z"
        }
      },
      "userId": "string",
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `balanceDiff` | number |  |
| `createdAt` | date |  |
| `id` | string |  |
| `note` | string |  |
| `policyId` | string |  |
| `status` | object |  |
| `status.changedAt` | date |  |
| `status.changedByUserId` | string |  |
| `status.changedByUserName` | string |  |
| `status.changedForUserName` | string |  |
| `status.note` | string |  |
| `status.statusType` | string |  |
| `timeOffPeriod` | object |  |
| `timeOffPeriod.halfDay` | boolean |  |
| `timeOffPeriod.halfDayHours` | object |  |
| `timeOffPeriod.halfDayHours.end` | date |  |
| `timeOffPeriod.halfDayHours.start` | date |  |
| `timeOffPeriod.halfDayPeriod` | string |  |
| `timeOffPeriod.period` | object |  |
| `timeOffPeriod.period.end` | date |  |
| `timeOffPeriod.period.start` | date |  |
| `userId` | string |  |
| `workspaceId` | string |  |

## Native endpoint

Through the native Clockify API, this operation is `PATCH workspaces/:workspaceId/time-off/policies/:policyId/requests/:requestId` (base URL `https://api.clockify.me/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/change-time-off-request-status.md) for the provider-specific parameters and requirements.

