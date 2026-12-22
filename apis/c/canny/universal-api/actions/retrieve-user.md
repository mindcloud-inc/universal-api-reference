# Canny: Retrieve User

Retrieves a single user from Canny.

```
POST https://connect.mindcloud.co/v2/universal/apps/canny/actions/retrieve-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Canny `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/canny/actions/retrieve-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/canny/actions/retrieve-user/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | no |  |
| `id` | string | no |  |
| `userID` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "alias": "string",
      "avatarURL": "https://example.com",
      "companies": [
        {}
      ],
      "created": "2026-05-07T12:00:00.000Z",
      "customFields": {},
      "email": "ava@example.com",
      "id": "string",
      "isAdmin": true,
      "lastActivity": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "url": "https://example.com",
      "userID": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alias` | string |  |
| `avatarURL` | string |  |
| `companies` | array<object> |  |
| `created` | date |  |
| `customFields` | object |  |
| `email` | string |  |
| `id` | string |  |
| `isAdmin` | boolean |  |
| `lastActivity` | date |  |
| `name` | string |  |
| `url` | string |  |
| `userID` | string |  |

## Native endpoint

Through the native Canny API, this operation is `POST /v1/users/retrieve` (base URL `https://canny.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-user.md) for the provider-specific parameters and requirements.

