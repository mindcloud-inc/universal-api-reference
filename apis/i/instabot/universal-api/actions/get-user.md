# Instabot: Get User

Retrieves a user from Instabot.

```
POST https://connect.mindcloud.co/v2/universal/apps/instabot/actions/get-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Instabot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instabot/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instabot/actions/get-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Instabot user object identifier. |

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

Through the native Instabot API, this operation is `GET /users/:id` (base URL `https://api.instabot.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user.md) for the provider-specific parameters and requirements.

