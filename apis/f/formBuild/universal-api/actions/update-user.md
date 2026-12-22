# 123FormBuild: Update User

Updates an existing user in 123FormBuilder.

```
POST https://connect.mindcloud.co/v2/universal/apps/formBuild/actions/update-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 123FormBuild `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/formBuild/actions/update-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "identifier": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/formBuild/actions/update-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "identifier": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `identifier` | string | yes | The identifier of the user to update |
| `email` | string | no | Email for the user |
| `password` | string | no | Password for the user |
| `passhash` | string | no | Hashed password for the user |
| `admin` | number | no | Admin flag for the user |
| `companyName` | string | no | Company name for the user |
| `allowCreateForm` | number | no | Permission to create forms |
| `allowDuplicateForm` | number | no | Permission to duplicate forms |
| `allowDeleteForm` | number | no | Permission to delete forms |
| `canManageGroups` | number | no | Permission to manage groups |
| `canManageUsers` | number | no | Permission to manage users |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native 123FormBuild API returns.

## Native endpoint

Through the native 123FormBuild API, this operation is `PUT /users/{identifier}` (base URL `https://api.123formbuilder.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-user.md) for the provider-specific parameters and requirements.

