# LoginRadius: Assign Roles in Organization

Updates a user's organization roles in LoginRadius.

```
POST https://connect.mindcloud.co/v2/universal/apps/loginRadius/actions/assign-roles-in-organization/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LoginRadius `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loginRadius/actions/assign-roles-in-organization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orgId": "string",
    "roleId": "string",
    "uid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loginRadius/actions/assign-roles-in-organization/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orgId": "string",
      "roleId": "string",
      "uid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orgId` | string | yes | Organization ID in which to assign roles. |
| `roleId` | string | yes | Role ID to assign within the organization. |
| `uid` | string | yes | UID of the user to assign roles to. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native LoginRadius API returns.

## Native endpoint

Through the native LoginRadius API, this operation is `PUT /v2/manage/account/:uid/orgcontext/:orgId/roles` (base URL `https://api.loginradius.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/assign-roles-in-organization.md) for the provider-specific parameters and requirements.

