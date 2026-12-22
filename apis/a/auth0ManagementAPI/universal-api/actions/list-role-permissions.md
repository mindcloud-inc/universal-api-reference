# Auth0 Management: List Role Permissions

Retrieves permissions assigned to a role in Auth0 Management API.

```
POST https://connect.mindcloud.co/v2/universal/apps/auth0ManagementAPI/actions/list-role-permissions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Auth0 Management `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/auth0ManagementAPI/actions/list-role-permissions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/auth0ManagementAPI/actions/list-role-permissions/run', {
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
      "description": "string",
      "permission_name": "Ava Chen",
      "resource_server_identifier": "string",
      "resource_server_name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `permission_name` | string |  |
| `resource_server_identifier` | string |  |
| `resource_server_name` | string |  |

## Native endpoint

Through the native Auth0 Management API, this operation is `GET /roles/{id}/permissions` (base URL `https://{{credentials.tenantDomain}}/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-role-permissions.md) for the provider-specific parameters and requirements.

