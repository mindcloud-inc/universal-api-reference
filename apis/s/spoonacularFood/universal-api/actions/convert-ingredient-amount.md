# Spoonacular Food: Convert Ingredient Amount

Converts ingredient amounts in Spoonacular Food.

```
POST https://connect.mindcloud.co/v2/universal/apps/spoonacularFood/actions/convert-ingredient-amount/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Spoonacular Food `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spoonacularFood/actions/convert-ingredient-amount/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ingredientName": "Ava Chen",
    "sourceAmount": 1,
    "sourceUnit": "string",
    "targetUnit": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/spoonacularFood/actions/convert-ingredient-amount/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ingredientName": "Ava Chen",
      "sourceAmount": 1,
      "sourceUnit": "string",
      "targetUnit": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ingredientName` | string | yes | Ingredient to convert. |
| `sourceAmount` | number | yes | Amount to convert from. |
| `sourceUnit` | string | yes | Unit to convert from. |
| `targetUnit` | string | yes | Unit to convert to. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "answer": "string",
      "sourceAmount": 1,
      "sourceUnit": "string",
      "targetAmount": 1,
      "targetUnit": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `answer` | string |  |
| `sourceAmount` | number |  |
| `sourceUnit` | string |  |
| `targetAmount` | number |  |
| `targetUnit` | string |  |

## Native endpoint

Through the native Spoonacular Food API, this operation is `GET /recipes/convert` (base URL `https://api.spoonacular.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/convert-ingredient-amount.md) for the provider-specific parameters and requirements.

