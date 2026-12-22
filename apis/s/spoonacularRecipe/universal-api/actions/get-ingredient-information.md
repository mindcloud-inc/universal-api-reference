# Spoonacular Recipe: Get Ingredient Information

Retrieves detailed ingredient information from Spoonacular.

```
POST https://connect.mindcloud.co/v2/universal/apps/spoonacularRecipe/actions/get-ingredient-information/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Spoonacular Recipe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spoonacularRecipe/actions/get-ingredient-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/spoonacularRecipe/actions/get-ingredient-information/run', {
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
      "amount": 1,
      "id": 1,
      "image": "string",
      "name": "Ava Chen",
      "nutrition": {},
      "unit": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number |  |
| `id` | number |  |
| `image` | string |  |
| `name` | string |  |
| `nutrition` | object |  |
| `unit` | string |  |

## Native endpoint

Through the native Spoonacular Recipe API, this operation is `GET /food/ingredients/{id}/information` (base URL `https://api.spoonacular.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ingredient-information.md) for the provider-specific parameters and requirements.

