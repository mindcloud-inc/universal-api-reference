# KleverKey: List Permissions



```
POST https://connect.mindcloud.co/v2/universal/apps/kleverKey/actions/list-permissions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a KleverKey `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kleverKey/actions/list-permissions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kleverKey/actions/list-permissions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationId": 1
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
| `organizationId` | number | yes | Organization ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dateCreated": "2026-05-07T12:00:00.000Z",
      "dateGranted": "2026-05-07T12:00:00.000Z",
      "dateUpdated": "2026-05-07T12:00:00.000Z",
      "displayName": "Ava Chen",
      "id": 1,
      "isNotificationEnabled": true,
      "isSynced": true,
      "lock": {},
      "lockName": "Ava Chen",
      "permissionStatus": 1,
      "permissionTypeSet": 1,
      "user": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dateCreated` | date |  |
| `dateGranted` | date |  |
| `dateUpdated` | date |  |
| `displayName` | string |  |
| `id` | number |  |
| `isNotificationEnabled` | boolean |  |
| `isSynced` | boolean |  |
| `lock` | object |  |
| `lockName` | string |  |
| `permissionStatus` | number |  |
| `permissionTypeSet` | number |  |
| `user` | object |  |

## Native endpoint

Through the native KleverKey API, this operation is `GET /api/v1/organizations/:organizationId/permissions` (base URL `https://api.kleverkey.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-permissions.md) for the provider-specific parameters and requirements.

