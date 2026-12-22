# Facebook: Create Instagram Image Container



```
POST https://connect.mindcloud.co/v2/universal/apps/facebook/actions/create-instagram-image-container/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Facebook `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/facebook/actions/create-instagram-image-container/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "instagramAccountId": "string",
    "imageUrl": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/facebook/actions/create-instagram-image-container/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "instagramAccountId": "string",
      "imageUrl": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `instagramAccountId` | string | yes | Professional Instagram account ID linked to your Facebook Page. Use Get Page with instagram_business_account to discover it. |
| `imageUrl` | string | yes | Public JPEG URL. Maximum 8 MB; aspect ratio 4:5 to 1.91:1. |
| `caption` | string | no | Caption with hashtags and mentions. Omit for carousel children. |
| `altText` | string | no |  |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `isCarouselItem` | boolean | no |  |
| `isAiGenerated` | boolean | no | Do not set on carousel children; set on the carousel parent. |
| `locationId` | string | no |  |
| `isPaidPartnership` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |

## Native endpoint

Through the native Facebook API, this operation is `POST https://graph.facebook.com/v26.0/:instagramAccountId/media` (base URL `https://graph.facebook.com/v25.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-instagram-image-container.md) for the provider-specific parameters and requirements.

