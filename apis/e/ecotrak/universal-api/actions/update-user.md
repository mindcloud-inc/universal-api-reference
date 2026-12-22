# Ecotrak: Update User

Updates an existing user in Ecotrak.

```
POST https://connect.mindcloud.co/v2/universal/apps/ecotrak/actions/update-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ecotrak `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ecotrak/actions/update-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": 1,
    "companyId": 1,
    "email": "ava@example.com",
    "firstName": "Ava",
    "lastName": "Chen",
    "jobTitleId": 1,
    "ssoUser": true,
    "timezone": "string",
    "nteLimit": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ecotrak/actions/update-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userId": 1,
      "companyId": 1,
      "email": "ava@example.com",
      "firstName": "Ava",
      "lastName": "Chen",
      "jobTitleId": 1,
      "ssoUser": true,
      "timezone": "string",
      "nteLimit": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | number | yes | Ecotrak user ID. |
| `companyId` | number | yes | Ecotrak company ID. |
| `email` | string | yes | User email address. |
| `firstName` | string | yes | User first name. |
| `lastName` | string | yes | User last name. |
| `jobTitleId` | number | yes | Ecotrak job title ID. |
| `ssoUser` | boolean | yes | Whether the user authenticates via SSO. |
| `password` | string | no | Password for non-SSO users. |
| `timezone` | string | yes | User timezone. |
| `nteLimit` | number | yes | Maximum not-to-exceed limit. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Ecotrak API returns.

## Native endpoint

Through the native Ecotrak API, this operation is `PUT /v2/user/:user_id` (base URL `https://api.ecotrak.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-user.md) for the provider-specific parameters and requirements.

