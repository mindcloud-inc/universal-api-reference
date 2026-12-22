# <img src="https://images.mindcloud.co/apps/icons/cocktaildb_1785426396167.png" alt="CocktailDB logo" width="28" height="28"> CocktailDB: Universal API

Search cocktail recipes, look up drinks and ingredients, and filter the CocktailDB catalog using a production API key.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cocktailDB/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.thecocktaildb.com/
- **Vendor API docs:** https://www.thecocktaildb.com/api.php

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Filter Cocktails by Alcoholic Status](actions/filter-cocktails-by-alcoholic-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cocktailDB/actions/filter-cocktails-by-alcoholic-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "alcoholicStatus": "string"
  }
}'
```

## Actions (14)

### Alcoholic Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Alcoholic Filters](actions/list-alcoholic-filters.md) | read |  |

### Cocktail

| Action | Operation | Description |
| --- | --- | --- |
| [Filter Cocktails by Alcoholic Status](actions/filter-cocktails-by-alcoholic-status.md) | read |  |
| [Filter Cocktails by Category](actions/filter-cocktails-by-category.md) | read |  |
| [Filter Cocktails by Glass](actions/filter-cocktails-by-glass.md) | read |  |
| [Filter Cocktails by Ingredient](actions/filter-cocktails-by-ingredient.md) | read |  |
| [Get Cocktail Details](actions/get-cocktail-details.md) | read |  |
| [Get Random Cocktail](actions/get-random-cocktail.md) | read |  |
| [List Cocktails by First Letter](actions/list-cocktails-by-first-letter.md) | read |  |
| [Search Cocktails by Name](actions/search-cocktails-by-name.md) | read |  |

### Cocktail Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Cocktail Categories](actions/list-cocktail-categories.md) | read |  |

### Cocktail Glass

| Action | Operation | Description |
| --- | --- | --- |
| [List Cocktail Glasses](actions/list-cocktail-glasses.md) | read |  |

### Ingredient

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ingredient Details](actions/get-ingredient-details.md) | read |  |
| [List Ingredients](actions/list-ingredients.md) | read |  |
| [Search Ingredients by Name](actions/search-ingredients-by-name.md) | read |  |

