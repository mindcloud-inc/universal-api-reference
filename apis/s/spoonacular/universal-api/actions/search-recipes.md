# Spoonacular: Search Recipes

Searches Spoonacular recipes with advanced filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/spoonacular/actions/search-recipes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Spoonacular `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spoonacular/actions/search-recipes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/spoonacular/actions/search-recipes/run', {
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
| `addRecipeNutrition` | string | no | Include recipe nutrition in the results. |
| `cuisine` | string | no | One or more cuisines, comma separated. |
| `diet` | string | no | Restrict recipes to a diet. |
| `number` | string | no | The number of recipes to return. |
| `offset` | string | no | How many matching recipes to skip. |
| `query` | string | no | The natural language recipe search query. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "number": 1,
      "offset": 1,
      "results": [
        {}
      ],
      "totalResults": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `number` | number | How many results were requested. |
| `offset` | number | How many matches were skipped. |
| `results` | array<object> | The matching recipes. |
| `totalResults` | number | The total number of matching recipes. |

## Native endpoint

Through the native Spoonacular API, this operation is `GET /recipes/complexSearch` (base URL `https://api.spoonacular.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-recipes.md) for the provider-specific parameters and requirements.

