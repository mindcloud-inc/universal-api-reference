# Placedog: List Images

Retrieves available Placedog image IDs and attribution details.

```
POST https://connect.mindcloud.co/v2/universal/apps/placedog/actions/list-images/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Placedog `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/placedog/actions/list-images/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/placedog/actions/list-images/run', {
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
      "attributionName": "Ava Chen",
      "attributionUrl": "https://example.com",
      "id": 1,
      "placeholderUrl": "https://example.com",
      "sampleImageUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributionName` | string |  |
| `attributionUrl` | string |  |
| `id` | number |  |
| `placeholderUrl` | string |  |
| `sampleImageUrl` | string |  |

## Native endpoint

Through the native Placedog API, this operation is `GET /images` (base URL `https://placedog.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-images.md) for the provider-specific parameters and requirements.

