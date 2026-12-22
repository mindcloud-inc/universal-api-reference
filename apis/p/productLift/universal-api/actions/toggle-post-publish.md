# ProductLift: Toggle Post Publish



```
POST https://connect.mindcloud.co/v2/universal/apps/productLift/actions/toggle-post-publish/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ProductLift `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/productLift/actions/toggle-post-publish/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/productLift/actions/toggle-post-publish/run', {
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
      "id": "string",
      "key": "string",
      "published": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `key` | string |  |
| `published` | boolean |  |

## Native endpoint

Through the native ProductLift API, this operation is `PUT /posts/{key}/toggle-publish` (base URL `https://mindcloud.productlift.dev/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/toggle-post-publish.md) for the provider-specific parameters and requirements.

