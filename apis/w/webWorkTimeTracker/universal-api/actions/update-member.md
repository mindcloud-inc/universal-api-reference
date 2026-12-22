# WebWork Time Tracker: Update Member

Updates an existing member in WebWork Time Tracker.

```
POST https://connect.mindcloud.co/v2/universal/apps/webWorkTimeTracker/actions/update-member/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WebWork Time Tracker `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webWorkTimeTracker/actions/update-member/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "memberId": 1,
    "workspaceId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webWorkTimeTracker/actions/update-member/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "memberId": 1,
      "workspaceId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `memberId` | number | yes |  |
| `workspaceId` | number | yes |  |
| `email` | string | no |  |
| `firstName` | string | no |  |
| `lastName` | string | no |  |
| `timezone` | string | no |  |
| `role` | string | no |  |
| `rateStatus` | number | no |  |
| `weeklyHoursLimit` | number | no |  |
| `removeAvatar` | number | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native WebWork Time Tracker API returns.

## Native endpoint

Through the native WebWork Time Tracker API, this operation is `PUT /members/:memberId` (base URL `https://api.webwork-tracker.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-member.md) for the provider-specific parameters and requirements.

