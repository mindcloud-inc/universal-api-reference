# Codeberg: List User OAuth2 Applications



```
POST https://connect.mindcloud.co/v2/universal/apps/codeberg/actions/list-user-oauth2-applications/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Codeberg `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/codeberg/actions/list-user-oauth2-applications/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/codeberg/actions/list-user-oauth2-applications/run', {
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
      "client_id": "string",
      "client_secret": "string",
      "confidential_client": true,
      "created": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "name": "Ava Chen",
      "redirect_uris": [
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
| `client_id` | string |  |
| `client_secret` | string |  |
| `confidential_client` | boolean |  |
| `created` | date |  |
| `id` | number |  |
| `name` | string |  |
| `redirect_uris` | array<string> |  |

## Native endpoint

Through the native Codeberg API, this operation is `GET /user/applications/oauth2` (base URL `https://codeberg.org/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-user-oauth2-applications.md) for the provider-specific parameters and requirements.

