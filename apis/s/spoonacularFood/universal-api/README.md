# <img src="https://images.mindcloud.co/apps/icons/favicon-spoonacular-com-48x48_1777650522577.png" alt="Spoonacular Food logo" width="28" height="28"> Spoonacular Food: Universal API

Use Spoonacular's Recipe, Food, and Nutrition API to search recipes, ingredients, grocery products, menu items, nutrition data, wine pairings, and food classifiers.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/spoonacularFood/latest
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://spoonacular.com/food-api
- **Vendor API docs:** https://spoonacular.com/food-api/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Recipes](actions/search-recipes.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spoonacularFood/actions/search-recipes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

## Actions (28)

### Food Image Classification

| Action | Operation | Description |
| --- | --- | --- |
| [Classify Food Image by URL](actions/classify-food-image-by-url.md) | read | Classifies a food image in Spoonacular Food by URL. |

### Food Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search All Food](actions/search-all-food.md) | read | Finds food content in Spoonacular Food by keyword. |

### Grocery Product

| Action | Operation | Description |
| --- | --- | --- |
| [Autocomplete Products](actions/autocomplete-products.md) | read | Finds product suggestions in Spoonacular Food by partial name. |
| [Get Product Information](actions/get-product-information.md) | read | Retrieves grocery product information from Spoonacular Food. |
| [Search Grocery Product by UPC](actions/search-grocery-product-by-upc.md) | read | Finds a grocery product in Spoonacular Food by UPC. |
| [Search Grocery Products](actions/search-grocery-products.md) | read | Finds grocery products in Spoonacular Food by keyword. |

### Ingredient

| Action | Operation | Description |
| --- | --- | --- |
| [Autocomplete Ingredients](actions/autocomplete-ingredients.md) | read | Finds ingredient suggestions in Spoonacular Food by partial name. |
| [Get Ingredient Information](actions/get-ingredient-information.md) | read | Retrieves ingredient information from Spoonacular Food. |
| [Search Ingredients](actions/search-ingredients.md) | read | Finds ingredients in Spoonacular Food by keyword. |

### Ingredient Conversion

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Ingredient Amount](actions/convert-ingredient-amount.md) | read | Converts ingredient amounts in Spoonacular Food. |

### Ingredient Substitute

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ingredient Substitutes](actions/get-ingredient-substitutes.md) | read | Retrieves ingredient substitutes from Spoonacular Food. |

### Menu Item

| Action | Operation | Description |
| --- | --- | --- |
| [Autocomplete Menu Items](actions/autocomplete-menu-items.md) | read | Finds menu item suggestions in Spoonacular Food by partial name. |
| [Get Menu Item Information](actions/get-menu-item-information.md) | read | Retrieves menu item information from Spoonacular Food. |
| [Search Menu Items](actions/search-menu-items.md) | read | Finds menu items in Spoonacular Food by keyword. |

### Nutrition Answer

| Action | Operation | Description |
| --- | --- | --- |
| [Quick Nutrition Answer](actions/quick-nutrition-answer.md) | read | Retrieves a nutrition answer from Spoonacular Food. |

### Recipe

| Action | Operation | Description |
| --- | --- | --- |
| [Autocomplete Recipes](actions/autocomplete-recipes.md) | read | Finds recipe suggestions in Spoonacular Food by partial title. |
| [Get Random Recipes](actions/get-random-recipes.md) | read | Retrieves random recipes from Spoonacular Food. |
| [Get Recipe Information](actions/get-recipe-information.md) | read | Retrieves recipe information from Spoonacular Food. |
| [Get Similar Recipes](actions/get-similar-recipes.md) | read | Retrieves similar recipes from Spoonacular Food. |
| [Search Recipes](actions/search-recipes.md) | read | Finds recipes in Spoonacular Food by keyword. |
| [Search Recipes by Ingredients](actions/search-recipes-by-ingredients.md) | read | Finds recipes in Spoonacular Food by ingredient list. |
| [Search Recipes by Nutrients](actions/search-recipes-by-nutrients.md) | read | Finds recipes in Spoonacular Food by nutrient limits. |

### Recipe Instruction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Analyzed Recipe Instructions](actions/get-analyzed-recipe-instructions.md) | read | Retrieves analyzed recipe instructions from Spoonacular Food. |

### Recipe Nutrition

| Action | Operation | Description |
| --- | --- | --- |
| [Get Recipe Nutrition](actions/get-recipe-nutrition.md) | read | Retrieves recipe nutrition data from Spoonacular Food. |

### Recipe Query

| Action | Operation | Description |
| --- | --- | --- |
| [Analyze Recipe Search Query](actions/analyze-recipe-search-query.md) | read | Retrieves parsed recipe query details from Spoonacular Food. |

### Recipe Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Summarize Recipe](actions/summarize-recipe.md) | read | Retrieves a recipe summary from Spoonacular Food. |

### Wine Pairing

| Action | Operation | Description |
| --- | --- | --- |
| [Get Wine Pairing](actions/get-wine-pairing.md) | read | Retrieves wine pairings from Spoonacular Food for a dish. |

### Wine Recommendation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Wine Recommendation](actions/get-wine-recommendation.md) | read | Retrieves wine recommendations from Spoonacular Food. |

