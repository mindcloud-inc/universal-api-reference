# Spoonacular Meal Planner: Get Analyzed Recipe Instructions

Retrieves analyzed recipe instructions from Spoonacular Meal Planner.

```
POST https://connect.mindcloud.co/v2/universal/apps/spoonacularMealPlanner/actions/get-analyzed-recipe-instructions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Spoonacular Meal Planner `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spoonacularMealPlanner/actions/get-analyzed-recipe-instructions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/spoonacularMealPlanner/actions/get-analyzed-recipe-instructions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Recipe ID. |
| `stepBreakdown` | boolean | no | Break analyzed instructions into steps. |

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

Through the native Spoonacular Meal Planner API, this operation is `GET /recipes/{id}/analyzedInstructions` (base URL `https://api.spoonacular.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-analyzed-recipe-instructions.md) for the provider-specific parameters and requirements.

