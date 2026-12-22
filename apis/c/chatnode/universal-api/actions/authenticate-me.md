# Chatnode: Authenticate Me



```
POST https://connect.mindcloud.co/v2/universal/apps/chatnode/actions/authenticate-me/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chatnode `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatnode/actions/authenticate-me/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatnode/actions/authenticate-me/run', {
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
      "id": 1,
      "name": "Ava Chen",
      "slug": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number | Numeric team identifier returned by Chatnode. |
| `name` | string | Team name associated with the API key. |
| `slug` | string | Team slug associated with the API key; this tenant returns the provided GUID-style team identifier. |

## Native endpoint

Through the native Chatnode API, this operation is `GET auth_me` (base URL `https://api.public.chatnode.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/authenticate-me.md) for the provider-specific parameters and requirements.

