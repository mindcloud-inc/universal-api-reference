# Leantime: Create User



```
POST https://connect.mindcloud.co/v2/universal/apps/leantime/actions/create-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Leantime `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leantime/actions/create-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "params.values.user": "new.user@example.com",
    "params.values.password": "string",
    "params.values.role": "20"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leantime/actions/create-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "params.values.user": "new.user@example.com",
      "params.values.password": "string",
      "params.values.role": "20"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `params.values.user` | string | yes | Username or email for the new user. Example: `new.user@example.com`. |
| `params.values.password` | string | yes | Password for the new user. |
| `params.values.role` | number | yes | Numeric role key for the user. Example: `20`. |
| `params.values.firstname` | string | no | User first name. |
| `params.values.lastname` | string | no | User last name. |
| `params.values.phone` | string | no | User phone number. |
| `params.values.status` | string | no | User status code. Default: `a`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Leantime API returns.

## Native endpoint

Through the native Leantime API, this operation is `POST /` (base URL `{{credentials.workspaceUrl}}/api/jsonrpc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-user.md) for the provider-specific parameters and requirements.

