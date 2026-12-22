# Spoonacular Meal Planner Universal API Examples

These examples use the MindCloud API key and Spoonacular Meal Planner connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Search Recipes by Ingredients

Finds recipes in Spoonacular Meal Planner by ingredients.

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

Example response:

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

See the full [Search Recipes by Ingredients action reference](actions/search-recipes-by-ingredients.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/spoonacularMealPlanner/latest/actions/search-recipes-by-ingredients).

## Add Meal Plan Template

Creates a meal plan template in Spoonacular Meal Planner.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spoonacularMealPlanner/actions/add-meal-plan-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/spoonacularMealPlanner/actions/add-meal-plan-template/run', {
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

Example response:

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "name": "Ava Chen",
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add Meal Plan Template action reference](actions/add-meal-plan-template.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/spoonacularMealPlanner/latest/actions/add-meal-plan-template).
