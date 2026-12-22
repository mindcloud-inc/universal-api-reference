# Printful: List OAuth Scopes

Retrieves available OAuth scopes for a Printful token.

```
POST https://connect.mindcloud.co/v2/universal/apps/printful/actions/list-o-auth-scopes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Printful `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/printful/actions/list-o-auth-scopes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/printful/actions/list-o-auth-scopes/run', {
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
      "scope": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `scope` | string |  |

## Native endpoint

Through the native Printful API, this operation is `GET /oauth/scopes` (base URL `https://api.printful.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-o-auth-scopes.md) for the provider-specific parameters and requirements.

