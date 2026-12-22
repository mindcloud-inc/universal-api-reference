# Product Fruits: Import Knowledge Base Categories



```
POST https://connect.mindcloud.co/v2/universal/apps/productFruits/actions/import-knowledge-base-categories/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Product Fruits `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/productFruits/actions/import-knowledge-base-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "categories[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/productFruits/actions/import-knowledge-base-categories/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "categories[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `categories[]` | array<object> | yes | Array of category objects to import or update. |
| `config.articleHandling` | string | no | Reserved import category handling mode; currently documented as error. |
| `config.slugConflictHandling` | string | no | How to handle slug conflicts: error or auto-number. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contents": [
        {
          "description": "string",
          "lang": "string",
          "slug": "string",
          "slug_state": "string",
          "status": "string",
          "title": "string"
        }
      ],
      "correlationId": "string",
      "icon": "string",
      "id": 1,
      "isFeatured": true,
      "order": 1,
      "parentCategoryId": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contents[].description` | string |  |
| `contents[].lang` | string |  |
| `contents[].slug` | string |  |
| `contents[].slug_state` | string |  |
| `contents[].status` | string |  |
| `contents[].title` | string |  |
| `correlationId` | string |  |
| `icon` | string |  |
| `id` | number |  |
| `isFeatured` | boolean |  |
| `order` | number |  |
| `parentCategoryId` | number |  |
| `status` | string |  |

## Native endpoint

Through the native Product Fruits API, this operation is `POST /v1/knowledgebase/categories/import` (base URL `https://api.productfruits.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/import-knowledge-base-categories.md) for the provider-specific parameters and requirements.

