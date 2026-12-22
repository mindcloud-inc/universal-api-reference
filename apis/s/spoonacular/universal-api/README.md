# <img src="https://images.mindcloud.co/apps/icons/spoonacular-icon-final_1776185030235.png" alt="Spoonacular logo" width="28" height="28"> Spoonacular: Universal API

Spoonacular provides recipe, ingredient, product, menu item, meal planning, wine, image analysis, and food utility APIs for food and cooking applications.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/spoonacular/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 106
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://spoonacular.com/food-api
- **Vendor API docs:** https://spoonacular.com/food-api/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Analyze a Recipe Search Query](actions/analyze-a-recipe-search-query.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spoonacular/actions/analyze-a-recipe-search-query/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "string"
  }
}'
```

## Actions (106)

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Add Custom Foods](actions/add-custom-foods.md) | create | Creates a custom food in Spoonacular. |
| [Add Meal Plan Template](actions/add-meal-plan-template.md) | create | Creates a meal plan template in Spoonacular. |
| [Add to Meal Plan](actions/add-to-meal-plan.md) | create | Adds an item to a Spoonacular meal plan. |
| [Add to Shopping List](actions/add-to-shopping-list.md) | create | Adds an item to a Spoonacular shopping list. |
| [Analyze a Recipe Search Query](actions/analyze-a-recipe-search-query.md) | read | Analyzes a recipe search query in Spoonacular. |
| [Analyze Recipe](actions/analyze-recipe.md) | read | Analyzes recipe data in Spoonacular. |
| [Analyze Recipe Instructions](actions/analyze-recipe-instructions.md) | read | Analyzes recipe instructions in Spoonacular. |
| [Autocomplete Ingredient Search](actions/autocomplete-ingredient-search.md) | read | Autocompletes ingredient names in Spoonacular. |
| [Autocomplete Menu Item Search](actions/autocomplete-menu-item-search.md) | read | Autocompletes menu items in Spoonacular. |
| [Autocomplete Product Search](actions/autocomplete-product-search.md) | read | Autocompletes grocery products in Spoonacular. |
| [Autocomplete Recipe Search](actions/autocomplete-recipe-search.md) | read | Autocompletes recipe names in Spoonacular. |
| [Classify Cuisine](actions/classify-cuisine.md) | read | Classifies a recipe cuisine with Spoonacular. |
| [Classify Grocery Product](actions/classify-grocery-product.md) | read | Classifies a grocery product with Spoonacular. |
| [Classify Grocery Product Bulk](actions/classify-grocery-product-bulk.md) | read | Classifies grocery products in bulk with Spoonacular. |
| [Clear Meal Plan Day](actions/clear-meal-plan-day.md) | delete | Clears a day from a Spoonacular meal plan. |
| [Compute Glycemic Load](actions/compute-glycemic-load.md) | read | Computes ingredient glycemic load with Spoonacular. |
| [Compute Ingredient Amount](actions/compute-ingredient-amount.md) | read | Computes an amount for a Spoonacular ingredient. |
| [Compute Shopping List](actions/compute-shopping-list.md) | read | Computes a shopping list with Spoonacular. |
| [Connect User](actions/connect-user.md) | create | Connects a user to Spoonacular meal planning. |
| [Conversation Suggests](actions/conversation-suggests.md) | read | Retrieves chatbot suggestions from Spoonacular. |
| [Convert Amounts](actions/convert-amounts.md) | read | Converts ingredient amounts in Spoonacular. |
| [Create Recipe Card](actions/create-recipe-card.md) | create | Creates a recipe card in Spoonacular. |
| [Delete from Meal Plan](actions/delete-from-meal-plan.md) | delete | Deletes an item from a Spoonacular meal plan. |
| [Delete from Shopping List](actions/delete-from-shopping-list.md) | delete | Deletes an item from a Spoonacular shopping list. |
| [Delete Meal Plan Template](actions/delete-meal-plan-template.md) | delete | Deletes a meal plan template from Spoonacular. |
| [Detect Food in Text](actions/detect-food-in-text.md) | read | Detects food entities in text with Spoonacular. |
| [Dish Pairing for Wine](actions/dish-pairing-for-wine.md) | read | Retrieves wine dish pairings from Spoonacular. |
| [Equipment by ID](actions/equipment-by-id.md) | read | Retrieves equipment data for a Spoonacular recipe. |
| [Equipment by ID Image](actions/equipment-by-id-image.md) | read | Retrieves a recipe equipment image from Spoonacular. |
| [Equipment by ID Widget](actions/equipment-by-id-widget.md) | read | Retrieves a recipe equipment widget from Spoonacular. |
| [Equipment Widget](actions/equipment-widget.md) | read | Generates a recipe equipment widget in Spoonacular. |
| [Estimate Nutrients from Image](actions/estimate-nutrients-from-image.md) | read | Estimates nutrients from an image in Spoonacular. |
| [Estimate Nutrition by Dish Name](actions/estimate-nutrition-by-dish-name.md) | read | Estimates nutrition for a dish name in Spoonacular. |
| [Extract Recipe from Website](actions/extract-recipe-from-website.md) | read | Extracts recipe data from a website with Spoonacular. |
| [Generate Meal Plan](actions/generate-meal-plan.md) | read | Generates a meal plan with Spoonacular. |
| [Generate Shopping List](actions/generate-shopping-list.md) | read | Generates a shopping list in Spoonacular. |
| [Get Analyzed Recipe Instructions](actions/get-analyzed-recipe-instructions.md) | read | Retrieves analyzed instructions for a Spoonacular recipe. |
| [Get Comparable Products](actions/get-comparable-products.md) | read | Retrieves comparable grocery products from Spoonacular. |
| [Get Ingredient Information](actions/get-ingredient-information.md) | read | Retrieves ingredient details from Spoonacular. |
| [Get Ingredient Substitutes](actions/get-ingredient-substitutes.md) | read | Retrieves ingredient substitutes from Spoonacular. |
| [Get Ingredient Substitutes by ID](actions/get-ingredient-substitutes-by-id.md) | read | Retrieves substitutes for a Spoonacular ingredient. |
| [Get Meal Plan Day](actions/get-meal-plan-day.md) | read | Retrieves a daily meal plan from Spoonacular. |
| [Get Meal Plan Template](actions/get-meal-plan-template.md) | read | Retrieves a meal plan template from Spoonacular. |
| [Get Meal Plan Templates](actions/get-meal-plan-templates.md) | read | Retrieves meal plan templates from Spoonacular. |
| [Get Meal Plan Week](actions/get-meal-plan-week.md) | read | Retrieves a weekly meal plan from Spoonacular. |
| [Get Menu Item Information](actions/get-menu-item-information.md) | read | Retrieves menu item details from Spoonacular. |
| [Get Product Information](actions/get-product-information.md) | read | Retrieves grocery product details from Spoonacular. |
| [Get Random Recipes](actions/get-random-recipes.md) | read | Retrieves random recipes from Spoonacular. |
| [Get Recipe Card](actions/get-recipe-card.md) | create | Retrieves a recipe card from Spoonacular. |
| [Get Recipe Information](actions/get-recipe-information.md) | read | Retrieves recipe details from Spoonacular. |
| [Get Recipe Information Bulk](actions/get-recipe-information-bulk.md) | read | Retrieves details for multiple Spoonacular recipes. |
| [Get Shopping List](actions/get-shopping-list.md) | read | Retrieves a shopping list from Spoonacular. |
| [Get Similar Recipes](actions/get-similar-recipes.md) | read | Retrieves recipes similar to a Spoonacular recipe. |
| [Image Analysis by File](actions/image-analysis-by-file.md) | read | Analyzes a food image with Spoonacular. |
| [Image Analysis by URL](actions/image-analysis-by-url.md) | read | Analyzes a food image URL with Spoonacular. |
| [Image Classification by File](actions/image-classification-by-file.md) | read | Classifies a food image with Spoonacular. |
| [Image Classification by URL](actions/image-classification-by-url.md) | read | Classifies a food image URL with Spoonacular. |
| [Ingredient Search](actions/ingredient-search.md) | read | Searches for ingredients in Spoonacular. |
| [Ingredients by ID](actions/ingredients-by-id.md) | read | Retrieves ingredient data for a Spoonacular recipe. |
| [Ingredients by ID Image](actions/ingredients-by-id-image.md) | read | Retrieves a recipe ingredients image from Spoonacular. |
| [Ingredients by ID Widget](actions/ingredients-by-id-widget.md) | read | Retrieves a recipe ingredients widget from Spoonacular. |
| [Ingredients Widget](actions/ingredients-widget.md) | read | Generates a recipe ingredients widget in Spoonacular. |
| [Map Ingredients to Grocery Products](actions/map-ingredients-to-grocery-products.md) | read | Maps ingredients to grocery products in Spoonacular. |
| [Menu Item Nutrition by ID Image](actions/menu-item-nutrition-by-id-image.md) | read | Retrieves a menu item nutrition image from Spoonacular. |
| [Menu Item Nutrition by ID Widget](actions/menu-item-nutrition-by-id-widget.md) | read | Retrieves a menu item nutrition widget from Spoonacular. |
| [Menu Item Nutrition Label Image](actions/menu-item-nutrition-label-image.md) | read | Retrieves a menu item nutrition label image from Spoonacular. |
| [Menu Item Nutrition Label Widget](actions/menu-item-nutrition-label-widget.md) | read | Retrieves a menu item nutrition label widget from Spoonacular. |
| [Nutrition by ID](actions/nutrition-by-id.md) | read | Retrieves nutrition data for a Spoonacular recipe. |
| [Parse Ingredients](actions/parse-ingredients.md) | read | Parses ingredient text in Spoonacular. |
| [Price Breakdown by ID](actions/price-breakdown-by-id.md) | read | Retrieves price breakdown data for a Spoonacular recipe. |
| [Price Breakdown by ID Image](actions/price-breakdown-by-id-image.md) | read | Retrieves a recipe price image from Spoonacular. |
| [Price Breakdown by ID Widget](actions/price-breakdown-by-id-widget.md) | read | Retrieves a recipe price widget from Spoonacular. |
| [Price Breakdown Widget](actions/price-breakdown-widget.md) | read | Generates a recipe price widget in Spoonacular. |
| [Product Nutrition by ID Image](actions/product-nutrition-by-id-image.md) | read | Retrieves a product nutrition image from Spoonacular. |
| [Product Nutrition by ID Widget](actions/product-nutrition-by-id-widget.md) | read | Retrieves a product nutrition widget from Spoonacular. |
| [Product Nutrition Label Image](actions/product-nutrition-label-image.md) | read | Retrieves a product nutrition label image from Spoonacular. |
| [Product Nutrition Label Widget](actions/product-nutrition-label-widget.md) | read | Retrieves a product nutrition label widget from Spoonacular. |
| [Quick Answer](actions/quick-answer.md) | read | Retrieves a quick food answer from Spoonacular. |
| [Random Food Joke](actions/random-food-joke.md) | read | Retrieves a random food joke from Spoonacular. |
| [Random Food Trivia](actions/random-food-trivia.md) | read | Retrieves random food trivia from Spoonacular. |
| [Recipe Nutrition by ID Image](actions/recipe-nutrition-by-id-image.md) | read | Retrieves a recipe nutrition image from Spoonacular. |
| [Recipe Nutrition by ID Widget](actions/recipe-nutrition-by-id-widget.md) | read | Retrieves a recipe nutrition widget from Spoonacular. |
| [Recipe Nutrition Label Image](actions/recipe-nutrition-label-image.md) | read | Retrieves a recipe nutrition label image from Spoonacular. |
| [Recipe Nutrition Label Widget](actions/recipe-nutrition-label-widget.md) | read | Retrieves a recipe nutrition label widget from Spoonacular. |
| [Recipe Nutrition Widget](actions/recipe-nutrition-widget.md) | read | Generates a recipe nutrition widget in Spoonacular. |
| [Recipe Taste by ID Image](actions/recipe-taste-by-id-image.md) | read | Retrieves a recipe taste image from Spoonacular. |
| [Recipe Taste by ID Widget](actions/recipe-taste-by-id-widget.md) | read | Retrieves a recipe taste widget from Spoonacular. |
| [Recipe Taste Widget](actions/recipe-taste-widget.md) | read | Generates a recipe taste widget in Spoonacular. |
| [Search All Food](actions/search-all-food.md) | read | Searches all food content in Spoonacular. |
| [Search Custom Foods](actions/search-custom-foods.md) | read | Searches custom foods in Spoonacular. |
| [Search Food Videos](actions/search-food-videos.md) | read | Searches food videos in Spoonacular. |
| [Search Grocery Products](actions/search-grocery-products.md) | read | Searches grocery products in Spoonacular. |
| [Search Grocery Products by UPC](actions/search-grocery-products-by-upc.md) | read | Retrieves a grocery product by UPC from Spoonacular. |
| [Search Menu Items](actions/search-menu-items.md) | read | Searches menu items in Spoonacular. |
| [Search Recipes](actions/search-recipes.md) | read | Searches Spoonacular recipes with advanced filters. |
| [Search Recipes by Ingredients](actions/search-recipes-by-ingredients.md) | read | Finds Spoonacular recipes by available ingredients. |
| [Search Recipes by Nutrients](actions/search-recipes-by-nutrients.md) | read | Finds Spoonacular recipes by nutrient limits. |
| [Search Recipes (Legacy)](actions/search-recipes-legacy.md) | read | Searches recipes in Spoonacular by query. |
| [Search Restaurants](actions/search-restaurants.md) | read | Searches for restaurants in Spoonacular. |
| [Search Site Content](actions/search-site-content.md) | read | Searches Spoonacular site content by query. |
| [Summarize Recipe](actions/summarize-recipe.md) | read | Retrieves a recipe summary from Spoonacular. |
| [Talk to Chatbot](actions/talk-to-chatbot.md) | read | Retrieves a chatbot response from Spoonacular. |
| [Taste by ID](actions/taste-by-id.md) | read | Retrieves taste data for a Spoonacular recipe. |
| [Wine Description](actions/wine-description.md) | read | Retrieves a wine description from Spoonacular. |
| [Wine Pairing](actions/wine-pairing.md) | read | Retrieves wine pairings for dishes from Spoonacular. |
| [Wine Recommendation](actions/wine-recommendation.md) | read | Retrieves wine recommendations from Spoonacular. |

