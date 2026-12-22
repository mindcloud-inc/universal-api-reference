# BunnyCDN: List Video Libraries

Retrieves all video libraries from BunnyCDN.

```
POST https://connect.mindcloud.co/v2/universal/apps/bunnyCDN/actions/list-video-libraries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BunnyCDN `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bunnyCDN/actions/list-video-libraries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bunnyCDN/actions/list-video-libraries/run', {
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
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | List of video libraries returned by Bunny. Empty when the tenant has no video libraries. |

## Native endpoint

Through the native BunnyCDN API, this operation is `GET /videolibrary` (base URL `https://api.bunny.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-video-libraries.md) for the provider-specific parameters and requirements.

