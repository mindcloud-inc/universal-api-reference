# Spoonacular Recipe: Autocomplete Ingredient Search

Finds ingredient name completions in Spoonacular.

```
POST https://connect.mindcloud.co/v2/universal/apps/spoonacularRecipe/actions/autocomplete-ingredient-search/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Spoonacular Recipe `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spoonacularRecipe/actions/autocomplete-ingredient-search/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/spoonacularRecipe/actions/autocomplete-ingredient-search/run', {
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
      "aisle": "string",
      "id": 1,
      "image": "string",
      "name": "Ava Chen",
      "possibleUnits": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `aisle` | string |  |
| `id` | number |  |
| `image` | string |  |
| `name` | string |  |
| `possibleUnits` | array<string> |  |

## Native endpoint

Through the native Spoonacular Recipe API, this operation is `GET /food/ingredients/autocomplete` (base URL `https://api.spoonacular.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/autocomplete-ingredient-search.md) for the provider-specific parameters and requirements.

