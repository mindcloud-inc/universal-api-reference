# Spoonacular Meal Planner: Search Recipes by Ingredients

Finds recipes in Spoonacular Meal Planner by ingredients.

```
POST https://connect.mindcloud.co/v2/universal/apps/spoonacularMealPlanner/actions/search-recipes-by-ingredients/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Spoonacular Meal Planner `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spoonacularMealPlanner/actions/search-recipes-by-ingredients/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ingredients": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/spoonacularMealPlanner/actions/search-recipes-by-ingredients/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ingredients": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ignorePantry` | boolean | no | Ignore typical pantry items. |
| `ingredients` | string | yes | Comma-separated ingredients that recipes should contain. |
| `ranking` | number | no | Rank by maximizing used ingredients (1) or minimizing missing ingredients (2). |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "image": "string",
      "imageType": "string",
      "likes": 1,
      "missedIngredientCount": 1,
      "missedIngredients": [
        {}
      ],
      "title": "string",
      "unusedIngredients": [
        {}
      ],
      "usedIngredientCount": 1,
      "usedIngredients": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |
| `image` | string |  |
| `imageType` | string |  |
| `likes` | number |  |
| `missedIngredientCount` | number |  |
| `missedIngredients` | array<object> |  |
| `title` | string |  |
| `unusedIngredients` | array<object> |  |
| `usedIngredientCount` | number |  |
| `usedIngredients` | array<object> |  |

## Native endpoint

Through the native Spoonacular Meal Planner API, this operation is `GET /recipes/findByIngredients` (base URL `https://api.spoonacular.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-recipes-by-ingredients.md) for the provider-specific parameters and requirements.

