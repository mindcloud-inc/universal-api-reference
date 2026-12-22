# ActivityInfo: List Billing Account Users

Retrieves users for an ActivityInfo billing account.

```
POST https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/list-billing-account-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ActivityInfo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/list-billing-account-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/list-billing-account-users/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | string | yes | ActivityInfo billing account ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "billingAccountRole": "string",
      "email": "ava@example.com",
      "lastLoginTime": 1,
      "name": "Ava Chen",
      "userId": "string",
      "userLicenseType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billingAccountRole` | string | Billing account role. |
| `email` | string | User email. |
| `lastLoginTime` | number | Last login time in milliseconds since epoch. |
| `name` | string | User name. |
| `userId` | string | User ID. |
| `userLicenseType` | string | Required license type. |

## Native endpoint

Through the native ActivityInfo API, this operation is `GET /resources/billingAccounts/:accountId/users` (base URL `https://www.activityinfo.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-billing-account-users.md) for the provider-specific parameters and requirements.

