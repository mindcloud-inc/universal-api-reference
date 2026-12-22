# Everhour: List Users

Retrieves users from Everhour.

```
POST https://connect.mindcloud.co/v2/universal/apps/everhour/actions/list-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Everhour `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/everhour/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/everhour/actions/list-users/run', {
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
      "avatarUrl": "https://example.com",
      "avatarUrlLarge": "https://example.com",
      "capacity": 1,
      "cost": 1,
      "costHistory": [
        {}
      ],
      "createdAt": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "enableResourcePlanner": true,
      "favorite": true,
      "groups": [
        {}
      ],
      "headline": "string",
      "id": 1,
      "isEmailVerified": true,
      "name": "Ava Chen",
      "permissions": {},
      "rate": 1,
      "resourcePlannerAccess": {},
      "role": "string",
      "status": "string",
      "timeTrackingPolicy": {},
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avatarUrl` | string |  |
| `avatarUrlLarge` | string |  |
| `capacity` | number |  |
| `cost` | number |  |
| `costHistory` | array<object> |  |
| `createdAt` | date |  |
| `email` | string |  |
| `enableResourcePlanner` | boolean |  |
| `favorite` | boolean |  |
| `groups` | array<object> |  |
| `headline` | string |  |
| `id` | number |  |
| `isEmailVerified` | boolean |  |
| `name` | string |  |
| `permissions` | object |  |
| `rate` | number |  |
| `resourcePlannerAccess` | object |  |
| `role` | string |  |
| `status` | string |  |
| `timeTrackingPolicy` | object |  |
| `type` | string |  |

## Native endpoint

Through the native Everhour API, this operation is `GET /team/users` (base URL `https://api.everhour.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-users.md) for the provider-specific parameters and requirements.

