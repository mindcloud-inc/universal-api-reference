# Autype: List Temporary Images

Retrieves temporary images from Autype.

```
POST https://connect.mindcloud.co/v2/universal/apps/autype/actions/list-temporary-images/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Autype `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/autype/actions/list-temporary-images/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/autype/actions/list-temporary-images/run', {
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
      "images": [
        {
          "createdAt": "2026-05-07T12:00:00.000Z",
          "expiresAt": "2026-05-07T12:00:00.000Z",
          "filename": "Ava Chen",
          "id": "string",
          "mimeType": "string",
          "refPath": "string",
          "sizeBytes": 1
        }
      ],
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `images[].createdAt` | date |  |
| `images[].expiresAt` | date |  |
| `images[].filename` | string |  |
| `images[].id` | string |  |
| `images[].mimeType` | string |  |
| `images[].refPath` | string |  |
| `images[].sizeBytes` | number |  |
| `total` | number |  |

## Native endpoint

Through the native Autype API, this operation is `GET /images` (base URL `https://api.autype.com/api/v1/dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-temporary-images.md) for the provider-specific parameters and requirements.

