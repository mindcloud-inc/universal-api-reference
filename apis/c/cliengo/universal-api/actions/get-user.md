# Cliengo: Get User



```
POST https://connect.mindcloud.co/v2/universal/apps/cliengo/actions/get-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cliengo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cliengo/actions/get-user/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cliengo/actions/get-user/run', {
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
| `userId` | string | yes | Identifier of the Cliengo user. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "allowedWebsiteIds": [
        "string"
      ],
      "alreadyClosedFirstModal": true,
      "companyId": "string",
      "creationDate": "2026-05-07T12:00:00.000Z",
      "deletable": true,
      "deleted": true,
      "delighted": true,
      "email": "ava@example.com",
      "hashId": "string",
      "id": "string",
      "imageUrl": "https://example.com",
      "intercomHashId": "string",
      "isEmailVerified": true,
      "isSuperUser": true,
      "isTempPassword": true,
      "language": "string",
      "migrations": {},
      "mobileNotificationsSilenced": true,
      "name": "Ava Chen",
      "notificationsSilenced": true,
      "permissions": [
        "string"
      ],
      "phone": "string",
      "privileges": "string",
      "roles": [
        "string"
      ],
      "thumbnailUrl": "https://example.com",
      "tutorials": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allowedWebsiteIds` | array<string> |  |
| `alreadyClosedFirstModal` | boolean |  |
| `companyId` | string |  |
| `creationDate` | date |  |
| `deletable` | boolean |  |
| `deleted` | boolean |  |
| `delighted` | boolean |  |
| `email` | string |  |
| `hashId` | string |  |
| `id` | string |  |
| `imageUrl` | string |  |
| `intercomHashId` | string |  |
| `isEmailVerified` | boolean |  |
| `isSuperUser` | boolean |  |
| `isTempPassword` | boolean |  |
| `language` | string |  |
| `migrations` | object |  |
| `mobileNotificationsSilenced` | boolean |  |
| `name` | string |  |
| `notificationsSilenced` | boolean |  |
| `permissions` | array<string> |  |
| `phone` | string |  |
| `privileges` | string |  |
| `roles` | array<string> |  |
| `thumbnailUrl` | string |  |
| `tutorials` | array |  |

## Native endpoint

Through the native Cliengo API, this operation is `GET /users/:userId` (base URL `https://api.cliengo.com/1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user.md) for the provider-specific parameters and requirements.

