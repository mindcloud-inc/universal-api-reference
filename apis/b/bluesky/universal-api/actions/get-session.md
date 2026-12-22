# Bluesky: Get Session

Retrieves the current Bluesky session details.

```
POST https://connect.mindcloud.co/v2/universal/apps/bluesky/actions/get-session/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bluesky `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bluesky/actions/get-session/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bluesky/actions/get-session/run', {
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
      "active": true,
      "did": "string",
      "didDoc": {},
      "email": "ava@example.com",
      "emailAuthFactor": true,
      "emailConfirmed": true,
      "handle": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `did` | string |  |
| `didDoc` | object |  |
| `email` | string |  |
| `emailAuthFactor` | boolean |  |
| `emailConfirmed` | boolean |  |
| `handle` | string |  |

## Native endpoint

Through the native Bluesky API, this operation is `GET /xrpc/com.atproto.server.getSession` (base URL `{{credentials.pdsUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-session.md) for the provider-specific parameters and requirements.

