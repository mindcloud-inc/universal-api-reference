# Codeberg: List Current User Public Keys



```
POST https://connect.mindcloud.co/v2/universal/apps/codeberg/actions/list-current-user-public-keys/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Codeberg `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/codeberg/actions/list-current-user-public-keys/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/codeberg/actions/list-current-user-public-keys/run', {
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
      "created_at": "2026-05-07T12:00:00.000Z",
      "fingerprint": "string",
      "id": 1,
      "key": "string",
      "key_type": "string",
      "read_only": true,
      "title": "string",
      "url": "https://example.com",
      "user": {
        "login": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | date |  |
| `fingerprint` | string |  |
| `id` | number |  |
| `key` | string |  |
| `key_type` | string |  |
| `read_only` | boolean |  |
| `title` | string |  |
| `url` | string |  |
| `user.login` | string |  |

## Native endpoint

Through the native Codeberg API, this operation is `GET /user/keys` (base URL `https://codeberg.org/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-current-user-public-keys.md) for the provider-specific parameters and requirements.

