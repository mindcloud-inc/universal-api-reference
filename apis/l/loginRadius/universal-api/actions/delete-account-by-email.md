# LoginRadius: Delete Account by Email

Deletes an existing account from LoginRadius by email.

```
POST https://connect.mindcloud.co/v2/universal/apps/loginRadius/actions/delete-account-by-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LoginRadius `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loginRadius/actions/delete-account-by-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "user@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loginRadius/actions/delete-account-by-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "user@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | yes | Email address of the account to delete. Example: `user@example.com`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `preventWebhook` | boolean | no | Whether to suppress LoginRadius webhook processing for the delete operation. Example: `true`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "isDeleted": true,
      "recordsDeleted": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `isDeleted` | boolean | Whether LoginRadius deleted the matching account. |
| `recordsDeleted` | number | Number of records deleted by the operation. |

## Native endpoint

Through the native LoginRadius API, this operation is `DELETE /identity/v2/manage/account` (base URL `https://api.loginradius.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-account-by-email.md) for the provider-specific parameters and requirements.

