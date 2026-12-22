# Spoonacular Recipe: Get Analyzed Recipe Instructions

Retrieves analyzed instructions for a Spoonacular recipe.

```
POST https://connect.mindcloud.co/v2/universal/apps/spoonacularRecipe/actions/get-analyzed-recipe-instructions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Spoonacular Recipe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spoonacularRecipe/actions/get-analyzed-recipe-instructions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/spoonacularRecipe/actions/get-analyzed-recipe-instructions/run', {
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
      "name": "Ava Chen",
      "steps": [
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
| `name` | string |  |
| `steps` | array<object> |  |

## Native endpoint

Through the native Spoonacular Recipe API, this operation is `GET /recipes/{id}/analyzedInstructions` (base URL `https://api.spoonacular.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-analyzed-recipe-instructions.md) for the provider-specific parameters and requirements.

