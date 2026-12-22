# <img src="https://images.mindcloud.co/apps/icons/favicon-spoonacular-com-48x48-1_1777908693463.png" alt="Spoonacular Recipe logo" width="28" height="28"> Spoonacular Recipe: Universal API

Search, inspect, analyze, and enrich recipes using Spoonacular's Recipe, Food, and Nutrition API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/spoonacularRecipe/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://spoonacular.com/food-api
- **Vendor API docs:** https://spoonacular.com/food-api/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Recipes](actions/search-recipes.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spoonacularRecipe/actions/search-recipes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Amount Conversion

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Recipe Amounts](actions/convert-recipe-amounts.md) | read | Converts ingredient amounts between units in Spoonacular. |

### Cuisine Classification

| Action | Operation | Description |
| --- | --- | --- |
| [Classify Cuisine](actions/classify-cuisine.md) | read | Classifies a recipe's cuisine in Spoonacular. |

### Ingredient

| Action | Operation | Description |
| --- | --- | --- |
| [Autocomplete Ingredient Search](actions/autocomplete-ingredient-search.md) | read | Finds ingredient name completions in Spoonacular. |
| [Get Ingredient Information](actions/get-ingredient-information.md) | read | Retrieves detailed ingredient information from Spoonacular. |
| [Ingredient Search](actions/ingredient-search.md) | read | Finds whole-food ingredients in Spoonacular. |

### Ingredient Amount

| Action | Operation | Description |
| --- | --- | --- |
| [Compute Ingredient Amount](actions/compute-ingredient-amount.md) | read | Computes ingredient amounts for nutrition goals in Spoonacular. |

### Ingredient Substitute

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ingredient Substitutes](actions/get-ingredient-substitutes.md) | read | Finds ingredient substitutes in Spoonacular by name. |
| [Get Ingredient Substitutes by ID](actions/get-ingredient-substitutes-by-id.md) | read | Finds ingredient substitutes in Spoonacular by ID. |

### Parsed Ingredient

| Action | Operation | Description |
| --- | --- | --- |
| [Parse Ingredients](actions/parse-ingredients.md) | read | Parses ingredients from plain text in Spoonacular. |

### Recipe

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Recipe from Website](actions/extract-recipe-from-website.md) | read | Extracts recipe data from a website in Spoonacular. |
| [Get Random Recipes](actions/get-random-recipes.md) | read | Retrieves random recipe results from Spoonacular. |
| [Get Recipe Information](actions/get-recipe-information.md) | read | Retrieves detailed recipe information from Spoonacular. |
| [Get Recipe Information Bulk](actions/get-recipe-information-bulk.md) | read | Retrieves information for multiple recipes from Spoonacular. |
| [Get Similar Recipes](actions/get-similar-recipes.md) | read | Retrieves recipes similar to a Spoonacular recipe. |
| [Search Recipes](actions/search-recipes.md) | read | Finds recipes in Spoonacular with advanced filters. |
| [Search Recipes by Ingredients](actions/search-recipes-by-ingredients.md) | read | Finds recipes in Spoonacular by ingredients. |
| [Search Recipes by Nutrients](actions/search-recipes-by-nutrients.md) | read | Finds recipes in Spoonacular by nutrient constraints. |

### Recipe Analysis

| Action | Operation | Description |
| --- | --- | --- |
| [Analyze Recipe](actions/analyze-recipe.md) | read | Analyzes raw recipe data in Spoonacular. |

### Recipe Card

| Action | Operation | Description |
| --- | --- | --- |
| [Create Recipe Card](actions/create-recipe-card.md) | read | Generates a recipe card from a Spoonacular recipe. |

### Recipe Instructions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Analyzed Recipe Instructions](actions/get-analyzed-recipe-instructions.md) | read | Retrieves analyzed instructions for a Spoonacular recipe. |

### Recipe Instructions Analysis

| Action | Operation | Description |
| --- | --- | --- |
| [Analyze Recipe Instructions](actions/analyze-recipe-instructions.md) | read | Analyzes recipe instructions in Spoonacular. |

### Recipe Query Analysis

| Action | Operation | Description |
| --- | --- | --- |
| [Analyze Recipe Search Query](actions/analyze-recipe-search-query.md) | read | Analyzes a recipe search query in Spoonacular. |

### Recipe Suggestion

| Action | Operation | Description |
| --- | --- | --- |
| [Autocomplete Recipe Search](actions/autocomplete-recipe-search.md) | read | Finds recipe name completions in Spoonacular. |

### Recipe Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Summarize Recipe](actions/summarize-recipe.md) | read | Retrieves a recipe summary from Spoonacular. |

