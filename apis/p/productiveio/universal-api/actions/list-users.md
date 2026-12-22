# Productive.io: List Users

Retrieves users from your Productive.io account.

```
POST https://connect.mindcloud.co/v2/universal/apps/productiveio/actions/list-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Productive.io `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/productiveio/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/productiveio/actions/list-users/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {
        "accountAccessExpiresAt": "string",
        "avatarUrl": "https://example.com",
        "defaultOrganizationId": 1,
        "defaultOrganizationSlug": "string",
        "email": "ava@example.com",
        "firstName": "Ava",
        "icalToken": "string",
        "intercomHash": "string",
        "lastName": "Chen",
        "locale": "string",
        "newsletterConsent": true,
        "newsletterConsentAt": "string",
        "preferences": "string",
        "ssoProvision": true,
        "sysadmin": true,
        "sysadminPermissions": [
          "string"
        ],
        "timeZone": "string",
        "twoFactorAuth": true,
        "updatedAt": "string"
      },
      "id": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes.accountAccessExpiresAt` | string |  |
| `attributes.avatarUrl` | string |  |
| `attributes.defaultOrganizationId` | number |  |
| `attributes.defaultOrganizationSlug` | string |  |
| `attributes.email` | string |  |
| `attributes.firstName` | string |  |
| `attributes.icalToken` | string |  |
| `attributes.intercomHash` | string |  |
| `attributes.lastName` | string |  |
| `attributes.locale` | string |  |
| `attributes.newsletterConsent` | boolean |  |
| `attributes.newsletterConsentAt` | string |  |
| `attributes.preferences` | string |  |
| `attributes.ssoProvision` | boolean |  |
| `attributes.sysadmin` | boolean |  |
| `attributes.sysadminPermissions` | array<string> |  |
| `attributes.timeZone` | string |  |
| `attributes.twoFactorAuth` | boolean |  |
| `attributes.updatedAt` | string |  |
| `id` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Productive.io API, this operation is `GET /users` (base URL `https://api.productive.io/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-users.md) for the provider-specific parameters and requirements.

