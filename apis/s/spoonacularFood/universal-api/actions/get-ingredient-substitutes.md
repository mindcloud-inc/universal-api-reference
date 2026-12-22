# Spoonacular Food: Get Ingredient Substitutes

Retrieves ingredient substitutes from Spoonacular Food.

```
POST https://connect.mindcloud.co/v2/universal/apps/spoonacularFood/actions/get-ingredient-substitutes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Spoonacular Food `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spoonacularFood/actions/get-ingredient-substitutes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ingredientName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/spoonacularFood/actions/get-ingredient-substitutes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ingredientName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ingredientName` | string | yes | Ingredient to find substitutes for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ingredientName": "Ava Chen",
      "message": "string",
      "status": "string",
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
| `ingredientName` | string |  |
| `message` | string |  |
| `status` | string |  |
| `substitutes` | array<string> |  |

## Native endpoint

Through the native Spoonacular Food API, this operation is `GET /food/ingredients/substitutes` (base URL `https://api.spoonacular.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ingredient-substitutes.md) for the provider-specific parameters and requirements.

