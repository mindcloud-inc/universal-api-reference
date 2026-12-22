# Alpha TransForm: Delete User Roles In Account

Deletes a user's account roles from Alpha TransForm.

```
POST https://connect.mindcloud.co/v2/universal/apps/alphaTransForm/actions/delete-user-roles-in-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Alpha TransForm `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/alphaTransForm/actions/delete-user-roles-in-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userIdToDelete": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/alphaTransForm/actions/delete-user-roles-in-account/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userIdToDelete": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | string | no | UserId |
| `userIdToDelete` | string | yes |  |
| `roles` | string | no | Comma delimited list of roles |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Alpha TransForm API returns.

## Native endpoint

Through the native Alpha TransForm API, this operation is `GET /deleteUserRolesInAccount/:userIdToDelete` (base URL `https://transform.alphasoftware.com/transformAPIVersion1.a5svc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-user-roles-in-account.md) for the provider-specific parameters and requirements.

