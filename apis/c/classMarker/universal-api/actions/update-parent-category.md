# ClassMarker: Update Parent Category



```
POST https://connect.mindcloud.co/v2/universal/apps/classMarker/actions/update-parent-category/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ClassMarker `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/classMarker/actions/update-parent-category/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "parentCategoryId": 1,
    "parentCategoryName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/classMarker/actions/update-parent-category/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "parentCategoryId": 1,
      "parentCategoryName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `parentCategoryId` | number | yes | Numeric ClassMarker parent category ID. |
| `parentCategoryName` | string | yes | Updated name for the parent category. |
| `verifyOnly` | boolean | no | Validate the request without updating the parent category. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "parentCategory": {
          "categories": [
            {
              "categoryId": 1,
              "categoryName": "Ava Chen",
              "parentCategoryId": 1
            }
          ],
          "parentCategoryId": 1,
          "parentCategoryName": "Ava Chen"
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.parentCategory.categories[].categoryId` | number |  |
| `data.parentCategory.categories[].categoryName` | string |  |
| `data.parentCategory.categories[].parentCategoryId` | number |  |
| `data.parentCategory.parentCategoryId` | number |  |
| `data.parentCategory.parentCategoryName` | string |  |

## Native endpoint

Through the native ClassMarker API, this operation is `PUT /v1/categories/parent_category/{parent_category_id}.json` (base URL `https://api.classmarker.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-parent-category.md) for the provider-specific parameters and requirements.

