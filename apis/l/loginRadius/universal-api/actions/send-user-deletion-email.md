# LoginRadius: Send User Deletion Email

Sends a user deletion email from LoginRadius.

```
POST https://connect.mindcloud.co/v2/universal/apps/loginRadius/actions/send-user-deletion-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LoginRadius `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loginRadius/actions/send-user-deletion-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accessToken": "seeded-access-token"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loginRadius/actions/send-user-deletion-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accessToken": "seeded-access-token"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accessToken` | string | yes | Access Token of the user requesting account deletion email. Example: `seeded-access-token`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `emailTemplate` | string | no | Optional LoginRadius email template name for the deletion message. Example: `delete-account-request`. |
| `deleteUrl` | string | no | Optional delete confirmation URL included in the deletion email. Example: `https://example.com/delete-account`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "isDeleteRequestAccepted": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `isDeleteRequestAccepted` | boolean | Whether LoginRadius accepted the user-deletion email request. |

## Native endpoint

Through the native LoginRadius API, this operation is `DELETE /identity/v2/auth/account` (base URL `https://api.loginradius.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-user-deletion-email.md) for the provider-specific parameters and requirements.

