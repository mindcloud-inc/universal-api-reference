# IgnitePost: List Default Images

Retrieves available default images from IgnitePost.

```
POST https://connect.mindcloud.co/v2/universal/apps/ignitePost/actions/list-default-images/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IgnitePost `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ignitePost/actions/list-default-images/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ignitePost/actions/list-default-images/run', {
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
      "key": "string",
      "label": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `key` | string | IgnitePOST image key used in preview and order requests. |
| `label` | string | Display name of the stock image. |
| `url` | string | Hosted URL for the stock image asset. |

## Native endpoint

Through the native IgnitePost API, this operation is `GET /images` (base URL `https://dashboard.ignitepost.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-default-images.md) for the provider-specific parameters and requirements.

