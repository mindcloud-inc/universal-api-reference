# MealDB: Search Meals by First Letter



```
POST https://connect.mindcloud.co/v2/universal/apps/mealDB/actions/search-meals-by-first-letter/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MealDB `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mealDB/actions/search-meals-by-first-letter/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "firstLetter": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mealDB/actions/search-meals-by-first-letter/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "firstLetter": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `firstLetter` | string | yes | Single letter used to search meal names. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "meals": [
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
| `meals` | array<object> | Native MealDB meals envelope. Each meal preserves idMeal, recipe metadata, strMealThumb, and strIngredient1 through strIngredient20 with matching strMeasure1 through strMeasure20 slots; no ingredient-array normalization is applied. |

## Native endpoint

Through the native MealDB API, this operation is `GET /search.php` (base URL `https://www.themealdb.com/api/json/v1/{{credentials.apiKey}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-meals-by-first-letter.md) for the provider-specific parameters and requirements.

