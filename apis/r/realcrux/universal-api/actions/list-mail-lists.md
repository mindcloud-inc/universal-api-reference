# Realcrux: List Mail Lists



```
POST https://connect.mindcloud.co/v2/universal/apps/realcrux/actions/list-mail-lists/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Realcrux `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/realcrux/actions/list-mail-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/realcrux/actions/list-mail-lists/run', {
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
      "data": [
        {}
      ],
      "pagination": {},
      "permissions": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | Mail lists returned by the authenticated Realcrux account. |
| `pagination` | object | Pagination metadata for the list collection. |
| `permissions` | object | Provider permission envelope for the list response; may be null. |

## Native endpoint

Through the native Realcrux API, this operation is `GET lists` (base URL `https://sendcrux.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-mail-lists.md) for the provider-specific parameters and requirements.

