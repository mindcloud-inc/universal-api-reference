# Make: Get Current Authorization

Returns current authorization details for the authenticated user, including the token scopes and authentication method used.

```
POST https://connect.mindcloud.co/v2/universal/apps/make/actions/get-current-authorization/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Make `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/make/actions/get-current-authorization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/make/actions/get-current-authorization/run', {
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
      "authUsed": "string",
      "scope": [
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
| `authUsed` | string | Authentication mode used by Make. |
| `scope` | array<string> | Scopes granted to the API token. |

## Native endpoint

Through the native Make API, this operation is `GET /users/me/current-authorization` (base URL `https://us2.make.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-authorization.md) for the provider-specific parameters and requirements.

