# Twist: Get Current User

Retrieves the current authenticated user from Twist.

```
POST https://connect.mindcloud.co/v2/universal/apps/twist/actions/get-current-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Twist `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/twist/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/twist/actions/get-current-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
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
      "avatarUrls": {
        "s195": "https://example.com",
        "s35": "https://example.com",
        "s60": "https://example.com",
        "s640": "https://example.com"
      },
      "bot": true,
      "clientId": "string",
      "dateFormat": "string",
      "defaultWorkspace": 1,
      "email": "ava@example.com",
      "emails": [
        {
          "email": "ava@example.com",
          "primary": true
        }
      ],
      "featureIdentifier": "string",
      "firstName": "Ava",
      "id": 1,
      "lang": "string",
      "name": "Ava Chen",
      "removed": true,
      "restricted": true,
      "scheduledBanners": [
        "string"
      ],
      "setupPending": true,
      "shortName": "Ava Chen",
      "snoozed": true,
      "theme": "string",
      "timeFormat": "string",
      "timezone": "string",
      "version": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avatarUrls.s195` | string |  |
| `avatarUrls.s35` | string |  |
| `avatarUrls.s60` | string |  |
| `avatarUrls.s640` | string |  |
| `bot` | boolean |  |
| `clientId` | string |  |
| `dateFormat` | string |  |
| `defaultWorkspace` | number |  |
| `email` | string |  |
| `emails[].email` | string |  |
| `emails[].primary` | boolean |  |
| `featureIdentifier` | string |  |
| `firstName` | string |  |
| `id` | number |  |
| `lang` | string |  |
| `name` | string |  |
| `removed` | boolean |  |
| `restricted` | boolean |  |
| `scheduledBanners[]` | string |  |
| `setupPending` | boolean |  |
| `shortName` | string |  |
| `snoozed` | boolean |  |
| `theme` | string |  |
| `timeFormat` | string |  |
| `timezone` | string |  |
| `version` | number |  |

## Native endpoint

Through the native Twist API, this operation is `GET /users/get_session_user` (base URL `https://api.twist.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-user.md) for the provider-specific parameters and requirements.

