# Patreon: Get Identity

Retrieves the authenticated user's profile from Patreon.

```
POST https://connect.mindcloud.co/v2/universal/apps/patreon/actions/get-identity/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Patreon `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/patreon/actions/get-identity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/patreon/actions/get-identity/run', {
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
      "data": {},
      "links": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Patreon JSON:API resource envelope for the authenticated user. |
| `links` | object | JSON:API links returned with the user resource. |

## Native endpoint

Through the native Patreon API, this operation is `GET /identity` (base URL `https://www.patreon.com/api/oauth2/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-identity.md) for the provider-specific parameters and requirements.

