# ClassMarker: Update Category



```
POST https://connect.mindcloud.co/v2/universal/apps/classMarker/actions/update-category/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ClassMarker `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/classMarker/actions/update-category/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "categoryId": 1,
    "categoryName": "Ava Chen",
    "parentCategoryId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/classMarker/actions/update-category/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "categoryId": 1,
      "categoryName": "Ava Chen",
      "parentCategoryId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `categoryId` | number | yes | Numeric ClassMarker category ID. |
| `categoryName` | string | yes | Updated name for the category. |
| `parentCategoryId` | number | yes | Numeric ClassMarker parent category ID that will own the category. |
| `verifyOnly` | boolean | no | Validate the request without updating the category. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "category": {
          "categoryId": 1,
          "categoryName": "Ava Chen",
          "parentCategoryId": 1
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
| `data.category.categoryId` | number |  |
| `data.category.categoryName` | string |  |
| `data.category.parentCategoryId` | number |  |

## Native endpoint

Through the native ClassMarker API, this operation is `PUT /v1/category/{category_id}.json` (base URL `https://api.classmarker.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-category.md) for the provider-specific parameters and requirements.

