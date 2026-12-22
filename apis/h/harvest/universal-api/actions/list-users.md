# Harvest: List Users

Retrieves users from Harvest.

```
POST https://connect.mindcloud.co/v2/universal/apps/harvest/actions/list-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Harvest `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/harvest/actions/list-users/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/harvest/actions/list-users/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "accessRoles": [
        "string"
      ],
      "avatarUrl": "https://example.com",
      "calendarIntegrationEnabled": true,
      "calendarIntegrationSource": "string",
      "canCreateProjects": true,
      "costRate": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "defaultHourlyRate": 1,
      "email": "ava@example.com",
      "firstName": "Ava",
      "hasAccessToAllFutureProjects": true,
      "id": 1,
      "isActive": true,
      "isContractor": true,
      "lastName": "Chen",
      "permissionsClaims": [
        "string"
      ],
      "roles": [
        "string"
      ],
      "telephone": "string",
      "timezone": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "weeklyCapacity": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accessRoles` | array<string> |  |
| `avatarUrl` | string |  |
| `calendarIntegrationEnabled` | boolean |  |
| `calendarIntegrationSource` | string |  |
| `canCreateProjects` | boolean |  |
| `costRate` | number |  |
| `createdAt` | date |  |
| `defaultHourlyRate` | number |  |
| `email` | string |  |
| `firstName` | string |  |
| `hasAccessToAllFutureProjects` | boolean |  |
| `id` | number |  |
| `isActive` | boolean |  |
| `isContractor` | boolean |  |
| `lastName` | string |  |
| `permissionsClaims` | array<string> |  |
| `roles` | array<string> |  |
| `telephone` | string |  |
| `timezone` | string |  |
| `updatedAt` | date |  |
| `weeklyCapacity` | number |  |

## Native endpoint

Through the native Harvest API, this operation is `GET /v2/users` (base URL `https://api.harvestapp.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-users.md) for the provider-specific parameters and requirements.

