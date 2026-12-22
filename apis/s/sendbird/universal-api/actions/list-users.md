# Sendbird: List Users



```
POST https://connect.mindcloud.co/v2/universal/apps/sendbird/actions/list-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sendbird `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendbird/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sendbird/actions/list-users/run', {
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
| `limit` | number | no | Number of users to return per page. Acceptable values are 1 to 100. |
| `activeMode` | string | no | Activation status filter: activated, deactivated, or all. |
| `showBot` | boolean | no | Include bots in the result set. |
| `nickname` | string | no | Exact nickname filter. |
| `nicknameStartsWith` | string | no | Prefix filter for nicknames. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `token` | string | no | Page token indicating the starting index of results to retrieve. |
| `userIds` | string | no | Comma-separated urlencoded user IDs to include. |
| `metadataKey` | string | no | Metadata key to filter on when paired with metadata values. |
| `metadataValuesIn` | string | no | Comma-separated metadata values used with Metadata Key. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": 1,
      "isActive": true,
      "nickname": "Ava Chen",
      "profileUrl": "https://example.com",
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | number |  |
| `isActive` | boolean |  |
| `nickname` | string |  |
| `profileUrl` | string |  |
| `userId` | string |  |

## Native endpoint

Through the native Sendbird API, this operation is `GET /users` (base URL `https://api-{{credentials.applicationId}}.sendbird.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-users.md) for the provider-specific parameters and requirements.

