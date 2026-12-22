# Tophhie Cloud: Get Blog Info

Retrieves blog information from Tophhie Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/tophhieCloud/actions/get-blog-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tophhie Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tophhieCloud/actions/get-blog-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tophhieCloud/actions/get-blog-info/run', {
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
      "description": "string",
      "icon": "https://example.com",
      "logo": "https://example.com",
      "title": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string | Blog description. |
| `icon` | string | Blog icon URL. |
| `logo` | string | Blog logo URL. |
| `title` | string | Blog title. |
| `url` | string | Blog URL. |

## Native endpoint

Through the native Tophhie Cloud API, this operation is `GET /blog/info` (base URL `https://api.tophhie.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-blog-info.md) for the provider-specific parameters and requirements.

