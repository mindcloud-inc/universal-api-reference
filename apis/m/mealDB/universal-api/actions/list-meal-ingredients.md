# MealDB: List Meal Ingredients



```
POST https://connect.mindcloud.co/v2/universal/apps/mealDB/actions/list-meal-ingredients/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MealDB `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mealDB/actions/list-meal-ingredients/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mealDB/actions/list-meal-ingredients/run', {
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
| `meals` | array<object> | Native MealDB meals envelope used for ingredient discovery. Each item preserves idIngredient, strIngredient, strDescription, strType, and strThumb. |

## Native endpoint

Through the native MealDB API, this operation is `GET /list.php?i=list` (base URL `https://www.themealdb.com/api/json/v1/{{credentials.apiKey}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-meal-ingredients.md) for the provider-specific parameters and requirements.

