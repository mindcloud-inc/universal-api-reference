# Spoonacular Food: Analyze Recipe Search Query

Retrieves parsed recipe query details from Spoonacular Food.

```
POST https://connect.mindcloud.co/v2/universal/apps/spoonacularFood/actions/analyze-recipe-search-query/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Spoonacular Food `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spoonacularFood/actions/analyze-recipe-search-query/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/spoonacularFood/actions/analyze-recipe-search-query/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "q": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `q` | string | yes | Recipe search query to analyze. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cuisines": [
        "string"
      ],
      "dishes": [
        {}
      ],
      "ingredients": [
        {}
      ],
      "modifiers": [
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
| `cuisines` | array<string> |  |
| `dishes` | array<object> |  |
| `ingredients` | array<object> |  |
| `modifiers` | array<string> |  |

## Native endpoint

Through the native Spoonacular Food API, this operation is `GET /recipes/queries/analyze` (base URL `https://api.spoonacular.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/analyze-recipe-search-query.md) for the provider-specific parameters and requirements.

