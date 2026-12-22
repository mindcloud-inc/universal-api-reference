# Spoonacular Meal Planner: Add to Shopping List

Creates a shopping list item in Spoonacular Meal Planner.

```
POST https://connect.mindcloud.co/v2/universal/apps/spoonacularMealPlanner/actions/add-to-shopping-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Spoonacular Meal Planner `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spoonacularMealPlanner/actions/add-to-shopping-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/spoonacularMealPlanner/actions/add-to-shopping-list/run', {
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
| `aisle` | string | no | Optional aisle for the item. |
| `hash` | string | no | Private hash returned by Connect User. |
| `item` | string | no | Shopping list item text, such as 1 package baking powder. |
| `parse` | string | no | Whether to parse the food item; set false for non-food items. |
| `username` | string | no | Spoonacular username returned by Connect User. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "aisles": [
        {}
      ],
      "cost": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `aisles` | array<object> |  |
| `cost` | number |  |

## Native endpoint

Through the native Spoonacular Meal Planner API, this operation is `POST /mealplanner/{username}/shopping-list/items` (base URL `https://api.spoonacular.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-to-shopping-list.md) for the provider-specific parameters and requirements.

