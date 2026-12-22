# WebWork Time Tracker: List Contracts

Retrieves workspace contracts from WebWork Time Tracker.

```
POST https://connect.mindcloud.co/v2/universal/apps/webWorkTimeTracker/actions/list-contracts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WebWork Time Tracker `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webWorkTimeTracker/actions/list-contracts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webWorkTimeTracker/actions/list-contracts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": 1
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
| `workspaceId` | number | yes |  |
| `projectId` | number | no |  |
| `userId` | number | no |  |
| `status` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contractName": "Ava Chen",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "currency": "string",
      "id": 1,
      "projectIcon": "string",
      "projectId": 1,
      "projectName": "Ava Chen",
      "rate": 1,
      "rateType": 1,
      "screenshots": "string",
      "screenshotsLabel": "string",
      "status": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "userEmail": "ava@example.com",
      "userFirstname": "Ava",
      "userId": 1,
      "userLastname": "Chen",
      "userRole": "string",
      "weeklyHoursLimit": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contractName` | string |  |
| `createdAt` | date |  |
| `currency` | string |  |
| `id` | number |  |
| `projectIcon` | string |  |
| `projectId` | number |  |
| `projectName` | string |  |
| `rate` | number |  |
| `rateType` | number |  |
| `screenshots` | string |  |
| `screenshotsLabel` | string |  |
| `status` | string |  |
| `updatedAt` | date |  |
| `userEmail` | string |  |
| `userFirstname` | string |  |
| `userId` | number |  |
| `userLastname` | string |  |
| `userRole` | string |  |
| `weeklyHoursLimit` | number |  |

## Native endpoint

Through the native WebWork Time Tracker API, this operation is `GET /contracts` (base URL `https://api.webwork-tracker.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-contracts.md) for the provider-specific parameters and requirements.

