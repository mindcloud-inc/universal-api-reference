# Timelink: Get User

Retrieves a user from the Timelink workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/timelink/actions/get-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Timelink `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timelink/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "01ABC..."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timelink/actions/get-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "01ABC..."
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The Timelink user ID. Example: `01ABC...`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "admin": 1,
      "appData": {},
      "color": "string",
      "companyId": "string",
      "createdAt": "string",
      "electronVersion": {},
      "email": "ava@example.com",
      "emailVerifiedAt": "ava@example.com",
      "extFields": {},
      "extToolId": {},
      "favorites": {},
      "firstName": "Ava",
      "frontendVersion": "string",
      "fullName": "Ava Chen",
      "hasInvitation": 1,
      "id": "string",
      "imageId": {},
      "invitation": {},
      "language": "string",
      "lastName": "Chen",
      "lastSync": {},
      "lastUsed": {},
      "needsInitialPassword": true,
      "settings": {},
      "syncActiveState": {},
      "timezone": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `admin` | number |  |
| `appData` | object |  |
| `color` | string |  |
| `companyId` | string |  |
| `createdAt` | string |  |
| `electronVersion` | object |  |
| `email` | string |  |
| `emailVerifiedAt` | string |  |
| `extFields` | object |  |
| `extToolId` | object |  |
| `favorites` | object |  |
| `firstName` | string |  |
| `frontendVersion` | string |  |
| `fullName` | string |  |
| `hasInvitation` | number |  |
| `id` | string |  |
| `imageId` | object |  |
| `invitation` | object |  |
| `language` | string |  |
| `lastName` | string |  |
| `lastSync` | object |  |
| `lastUsed` | object |  |
| `needsInitialPassword` | boolean |  |
| `settings` | object |  |
| `syncActiveState` | object |  |
| `timezone` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Timelink API, this operation is `GET /users/:id` (base URL `https://api.timelink.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user.md) for the provider-specific parameters and requirements.

