# eBay: List Item Aspects for Category

Returns a complete list of aspects for all of the leaf categories that belong to an eBay marketplace.

```
POST https://connect.mindcloud.co/v2/universal/apps/ebay/actions/list-item-aspects-for-category/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eBay `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ebay/actions/list-item-aspects-for-category/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "categoryId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ebay/actions/list-item-aspects-for-category/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "categoryId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `categoryId` | string | yes | The unique identifier of the leaf category for which aspects are being requested. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": {
        "categoryId": "string",
        "categoryName": "Ava Chen"
      },
      "categoryTreeNodeAncestors": [
        {
          "categoryId": "string",
          "categoryName": "Ava Chen",
          "categorySubtreeNodeHref": "string",
          "categoryTreeNodeLevel": 1
        }
      ],
      "categoryTreeNodeLevel": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category.categoryId` | string |  |
| `category.categoryName` | string |  |
| `categoryTreeNodeAncestors[].categoryId` | string |  |
| `categoryTreeNodeAncestors[].categoryName` | string |  |
| `categoryTreeNodeAncestors[].categorySubtreeNodeHref` | string |  |
| `categoryTreeNodeAncestors[].categoryTreeNodeLevel` | number |  |
| `categoryTreeNodeLevel` | number |  |

## Native endpoint

Through the native eBay API, this operation is `GET commerce/taxonomy/v1/category_tree/0/get_item_aspects_for_category` (base URL `https://api.ebay.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-item-aspects-for-category.md) for the provider-specific parameters and requirements.

