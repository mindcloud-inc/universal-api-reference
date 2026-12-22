# Timizer: List Team Members

Retrieves team members from Timizer.

```
POST https://connect.mindcloud.co/v2/universal/apps/timizer/actions/list-team-members/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Timizer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timizer/actions/list-team-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timizer/actions/list-team-members/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `teamId` | string | no | ID of the team. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "isActive": true,
      "isExternalUser": true,
      "joinedAt": "2026-05-07T12:00:00.000Z",
      "lastLoginAt": "2026-05-07T12:00:00.000Z",
      "role": "string",
      "teamId": 1,
      "user": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |
| `isActive` | boolean |  |
| `isExternalUser` | boolean |  |
| `joinedAt` | date |  |
| `lastLoginAt` | date |  |
| `role` | string |  |
| `teamId` | number |  |
| `user` | object |  |

## Native endpoint

Through the native Timizer API, this operation is `GET /app/admin-teams/:teamId/members` (base URL `https://api.timizer.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-team-members.md) for the provider-specific parameters and requirements.

