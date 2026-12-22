# Lightspeed Retail POS (X-Series): Get User

Retrieves a user from Lightspeed Retail POS (X-Series).

```
POST https://connect.mindcloud.co/v2/universal/apps/lightspeedRetailPOSXSeries/actions/get-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lightspeed Retail POS (X-Series) `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lightspeedRetailPOSXSeries/actions/get-user/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lightspeedRetailPOSXSeries/actions/get-user/run', {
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
| `userId` | string | yes | The Lightspeed user ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountType": "string",
      "createdAt": "string",
      "deletedAt": "string",
      "displayName": "Ava Chen",
      "email": "ava@example.com",
      "emailVerifiedAt": "ava@example.com",
      "enabled": "string",
      "enabledMfa": "string",
      "id": "string",
      "images": "string",
      "imageSource": "string",
      "isPrimaryUser": "string",
      "permissions": "string",
      "requirePasswordChange": "string",
      "restrictedOutletId": "string",
      "restrictedOutletIds": "string",
      "roles": "string",
      "rules": "string",
      "seenAt": "string",
      "switchId": "string",
      "targetDaily": "string",
      "targetMonthly": "string",
      "targetWeekly": "string",
      "timeUntilDeletion": "string",
      "updatedAt": "string",
      "username": "Ava Chen",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountType` | string |  |
| `createdAt` | string |  |
| `deletedAt` | string |  |
| `displayName` | string |  |
| `email` | string |  |
| `emailVerifiedAt` | string |  |
| `enabled` | string |  |
| `enabledMfa` | string |  |
| `id` | string |  |
| `images` | string |  |
| `imageSource` | string |  |
| `isPrimaryUser` | string |  |
| `permissions` | string |  |
| `requirePasswordChange` | string |  |
| `restrictedOutletId` | string |  |
| `restrictedOutletIds` | string |  |
| `roles` | string |  |
| `rules` | string |  |
| `seenAt` | string |  |
| `switchId` | string |  |
| `targetDaily` | string |  |
| `targetMonthly` | string |  |
| `targetWeekly` | string |  |
| `timeUntilDeletion` | string |  |
| `updatedAt` | string |  |
| `username` | string |  |
| `version` | string |  |

## Native endpoint

Through the native Lightspeed Retail POS (X-Series) API, this operation is `GET /api/2.0/users/:user_id` (base URL `https://{{credentials.authorizeRequest.domain_prefix}}.retail.lightspeed.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user.md) for the provider-specific parameters and requirements.

