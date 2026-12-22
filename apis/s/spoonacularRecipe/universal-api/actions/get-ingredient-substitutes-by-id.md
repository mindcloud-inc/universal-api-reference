# Spoonacular Recipe: Get Ingredient Substitutes by ID

Finds ingredient substitutes in Spoonacular by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/spoonacularRecipe/actions/get-ingredient-substitutes-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Spoonacular Recipe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spoonacularRecipe/actions/get-ingredient-substitutes-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/spoonacularRecipe/actions/get-ingredient-substitutes-by-id/run', {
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
      "ingredient": "string",
      "message": "string",
      "substitutes": [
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
| `ingredient` | string |  |
| `message` | string |  |
| `substitutes` | array<string> |  |

## Native endpoint

Through the native Spoonacular Recipe API, this operation is `GET /food/ingredients/{id}/substitutes` (base URL `https://api.spoonacular.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ingredient-substitutes-by-id.md) for the provider-specific parameters and requirements.

