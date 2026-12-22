# Product Fruits: List Knowledge Base Articles



```
POST https://connect.mindcloud.co/v2/universal/apps/productFruits/actions/list-knowledge-base-articles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Product Fruits `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/productFruits/actions/list-knowledge-base-articles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/productFruits/actions/list-knowledge-base-articles/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `correlationCategoryId` | string | no | Filter articles by category correlation ID. Omit for all articles or use null for uncategorized root articles. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "alternateSlugs": "string",
      "categoryId": 1,
      "contents": [
        {
          "correlationId": "string",
          "id": "string",
          "lang": "string",
          "lastModified": "2026-05-07T12:00:00.000Z",
          "published": true
        }
      ],
      "correlationId": "string",
      "featuredOrder": 1,
      "id": "string",
      "isFeatured": true,
      "isHidden": true,
      "isPrivate": true,
      "lastModified": "2026-05-07T12:00:00.000Z",
      "order": 1,
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alternateSlugs` | string |  |
| `categoryId` | number |  |
| `contents[].correlationId` | string |  |
| `contents[].id` | string |  |
| `contents[].lang` | string |  |
| `contents[].lastModified` | date |  |
| `contents[].published` | boolean |  |
| `correlationId` | string |  |
| `featuredOrder` | number |  |
| `id` | string |  |
| `isFeatured` | boolean |  |
| `isHidden` | boolean |  |
| `isPrivate` | boolean |  |
| `lastModified` | date |  |
| `order` | number |  |
| `version` | string |  |

## Native endpoint

Through the native Product Fruits API, this operation is `GET /v1/knowledgebase/articles` (base URL `https://api.productfruits.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-knowledge-base-articles.md) for the provider-specific parameters and requirements.

