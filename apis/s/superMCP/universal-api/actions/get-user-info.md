# SuperMCP: Get User Info



```
POST https://connect.mindcloud.co/v2/universal/apps/superMCP/actions/get-user-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SuperMCP `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/superMCP/actions/get-user-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/superMCP/actions/get-user-info/run', {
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
      "license": {},
      "product": {},
      "team": {},
      "user": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `license` | object | License and subscription details. |
| `product` | object | Product details. |
| `team` | object | Team details. |
| `user` | object | Authenticated user details. |

## Native endpoint

Through the native SuperMCP API, this operation is `POST /mcp/user_info` (base URL `https://mcp.supermetrics.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-info.md) for the provider-specific parameters and requirements.

