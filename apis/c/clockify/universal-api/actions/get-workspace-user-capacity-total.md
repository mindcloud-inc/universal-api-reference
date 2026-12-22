# Clockify: Get Workspace User Capacity Total

Retrieves a workspace user capacity total from Clockify.

```
POST https://connect.mindcloud.co/v2/universal/apps/clockify/actions/get-workspace-user-capacity-total/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clockify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clockify/actions/get-workspace-user-capacity-total/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "end": "string",
    "start": "string",
    "userId": "string",
    "workspaceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clockify/actions/get-workspace-user-capacity-total/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "end": "string",
      "start": "string",
      "userId": "string",
      "workspaceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `end` | string | yes |  |
| `page` | number | no |  |
| `pageSize` | number | no |  |
| `start` | string | yes |  |
| `userId` | string | yes |  |
| `workspaceId` | list<string> | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "capacityPerDay": 1,
      "totalHoursPerDay": [
        [
          {}
        ]
      ],
      "userId": "string",
      "userImage": "string",
      "userName": "Ava Chen",
      "userStatus": "string",
      "workingDays": "string",
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `capacityPerDay` | number |  |
| `totalHoursPerDay[]` | array<object> |  |
| `totalHoursPerDay[].date` | date |  |
| `totalHoursPerDay[].totalHours` | number |  |
| `userId` | string |  |
| `userImage` | string |  |
| `userName` | string |  |
| `userStatus` | string |  |
| `workingDays` | string |  |
| `workspaceId` | string |  |

## Native endpoint

Through the native Clockify API, this operation is `GET workspaces/:workspaceId/scheduling/assignments/users/:userId/totals` (base URL `https://api.clockify.me/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-workspace-user-capacity-total.md) for the provider-specific parameters and requirements.

