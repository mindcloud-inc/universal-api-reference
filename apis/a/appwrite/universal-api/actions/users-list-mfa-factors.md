# Appwrite: List factors

Retrieves a list of factors from your Appwrite project.

```
POST https://connect.mindcloud.co/v2/universal/apps/appwrite/actions/users-list-mfa-factors/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Appwrite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/appwrite/actions/users-list-mfa-factors/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/appwrite/actions/users-list-mfa-factors/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | string | yes | User ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "email": true,
      "phone": true,
      "recoveryCode": true,
      "totp": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | boolean | Can email be used for MFA challenge for this account. |
| `phone` | boolean | Can phone (SMS) be used for MFA challenge for this account. |
| `recoveryCode` | boolean | Can recovery code be used for MFA challenge for this account. |
| `totp` | boolean | Can TOTP be used for MFA challenge for this account. |

## Native endpoint

Through the native Appwrite API, this operation is `GET /users/{userId}/mfa/factors` (base URL `https://cloud.appwrite.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/users-list-mfa-factors.md) for the provider-specific parameters and requirements.

