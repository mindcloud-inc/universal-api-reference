# BASIC: Get project images

Retrieves project icon and background images from BASIC.

```
POST https://connect.mindcloud.co/v2/universal/apps/bASIC/actions/get-project-images/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BASIC `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bASIC/actions/get-project-images/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bASIC/actions/get-project-images/run', {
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
      "images": {
        "background": {
          "background_url": "https://example.com",
          "contentType": "string",
          "lastModified": "2026-05-07T12:00:00.000Z",
          "size": 1
        },
        "icon": {
          "contentType": "string",
          "icon_url": "https://example.com",
          "lastModified": "2026-05-07T12:00:00.000Z",
          "size": 1
        }
      },
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `images.background.background_url` | string |  |
| `images.background.contentType` | string |  |
| `images.background.lastModified` | date |  |
| `images.background.size` | number |  |
| `images.icon.contentType` | string |  |
| `images.icon.icon_url` | string |  |
| `images.icon.lastModified` | date |  |
| `images.icon.size` | number |  |
| `success` | boolean |  |

## Native endpoint

Through the native BASIC API, this operation is `GET /project/{id}/upload` (base URL `https://api.basic.tech`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project-images.md) for the provider-specific parameters and requirements.

