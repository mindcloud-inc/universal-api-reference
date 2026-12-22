# Instabot: List Users

Retrieves users from Instabot.

```
POST https://connect.mindcloud.co/v2/universal/apps/instabot/actions/list-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Instabot `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instabot/actions/list-users/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instabot/actions/list-users/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | string | no | User type selector. Instabot documents `all` for both anonymous and registered users. Default: `all`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createDate": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "developmentCompany": {
        "objectId": 1
      },
      "email": "ava@example.com",
      "friendlyName": "Ava Chen",
      "isDefaultFriendlyName": true,
      "isTestUser": true,
      "lastActivityDate": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "objectId": 1,
      "rowVersion": 1,
      "status": "string",
      "updateDate": "2026-05-07T12:00:00.000Z",
      "username": "Ava Chen",
      "userType": "string",
      "visitCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createDate` | date |  |
| `description` | string |  |
| `developmentCompany.objectId` | number |  |
| `email` | string |  |
| `friendlyName` | string |  |
| `isDefaultFriendlyName` | boolean |  |
| `isTestUser` | boolean |  |
| `lastActivityDate` | date |  |
| `name` | string |  |
| `objectId` | number |  |
| `rowVersion` | number |  |
| `status` | string |  |
| `updateDate` | date |  |
| `username` | string |  |
| `userType` | string |  |
| `visitCount` | number |  |

## Native endpoint

Through the native Instabot API, this operation is `GET /users` (base URL `https://api.instabot.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-users.md) for the provider-specific parameters and requirements.

