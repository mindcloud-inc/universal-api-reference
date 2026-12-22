# <img src="https://images.mindcloud.co/apps/icons/mealdb_1785426405168.png" alt="MealDB logo" width="28" height="28"> MealDB: Universal API

MealDB through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mealDB/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Filter Meals by Area](actions/filter-meals-by-area.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mealDB/actions/filter-meals-by-area/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "area": "string"
  }
}'
```

## Actions (10)

### Area

| Action | Operation | Description |
| --- | --- | --- |
| [List Meal Areas](actions/list-meal-areas.md) | read |  |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Meal Categories](actions/list-meal-categories.md) | read |  |

### Ingredient

| Action | Operation | Description |
| --- | --- | --- |
| [List Meal Ingredients](actions/list-meal-ingredients.md) | read |  |

### Meal

| Action | Operation | Description |
| --- | --- | --- |
| [Filter Meals by Area](actions/filter-meals-by-area.md) | read |  |
| [Filter Meals by Category](actions/filter-meals-by-category.md) | read |  |
| [Filter Meals by Ingredient](actions/filter-meals-by-ingredient.md) | read |  |
| [Get Meal by ID](actions/get-meal-by-id.md) | read |  |
| [Get Random Meal](actions/get-random-meal.md) | read |  |
| [Search Meals by First Letter](actions/search-meals-by-first-letter.md) | read |  |
| [Search Meals by Name](actions/search-meals-by-name.md) | read |  |

