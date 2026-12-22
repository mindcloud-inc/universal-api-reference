# AltTextify: List Images

Retrieves all account images from AltTextify.

```
POST https://connect.mindcloud.co/v2/universal/apps/altTextify/actions/list-images/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AltTextify `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/altTextify/actions/list-images/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/altTextify/actions/list-images/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "alt_text": [
        "string"
      ],
      "asset_id": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "image_source": "string",
      "tag": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alt_text` | array<string> |  |
| `asset_id` | string |  |
| `created_at` | date |  |
| `image_source` | string |  |
| `tag` | string |  |

## Native endpoint

Through the native AltTextify API, this operation is `GET /image` (base URL `https://api.alttextify.net/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-images.md) for the provider-specific parameters and requirements.

