# Polycom: List Tenant Members By Role

Lists tenant members in Poly Lens for a selected role.

```
POST https://connect.mindcloud.co/v2/universal/apps/polycom/actions/list-tenant-members-by-role/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Polycom `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/polycom/actions/list-tenant-members-by-role/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "query ListTenantMembersByRole($params: UserSearchParams!) { users(params: $params) { edges { node { user_id email email_verified last_ip logins_count last_login } } } }",
    "variables.params.grants[0].resourceId": "500c2d28-df9c-491a-84d7-a02ff4b2036d",
    "variables.params.grants[0].roles": "admin"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/polycom/actions/list-tenant-members-by-role/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "query ListTenantMembersByRole($params: UserSearchParams!) { users(params: $params) { edges { node { user_id email email_verified last_ip logins_count last_login } } } }",
      "variables.params.grants[0].resourceId": "500c2d28-df9c-491a-84d7-a02ff4b2036d",
      "variables.params.grants[0].roles": "admin"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | GraphQL document for the tenant-member search. Default: `query ListTenantMembersByRole($params: UserSearchParams!) { users(params: $params) { edges { node { user_id email email_verified last_ip logins_count last_login } } } }`. |
| `variables.params.grants[0].resourceId` | string | yes | The tenant to search for users. Example: `500c2d28-df9c-491a-84d7-a02ff4b2036d`. |
| `variables.params.grants[0].roles` | string | yes | Supported Poly Lens roles include admin, it-admin, user, and device_user. Default: `admin`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "email": "ava@example.com",
      "email_verified": true,
      "last_ip": "string",
      "last_login": "2026-05-07T12:00:00.000Z",
      "logins_count": 1,
      "user_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string |  |
| `email_verified` | boolean |  |
| `last_ip` | string |  |
| `last_login` | date |  |
| `logins_count` | number |  |
| `user_id` | string |  |

## Native endpoint

Through the native Polycom API, this operation is `POST /graphql` (base URL `https://api.silica-prod01.io.lens.poly.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-tenant-members-by-role.md) for the provider-specific parameters and requirements.

