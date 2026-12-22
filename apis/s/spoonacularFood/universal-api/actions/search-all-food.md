# Spoonacular Food: Search All Food

Finds food content in Spoonacular Food by keyword.

```
POST https://connect.mindcloud.co/v2/universal/apps/spoonacularFood/actions/search-all-food/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Spoonacular Food `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spoonacularFood/actions/search-all-food/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/spoonacularFood/actions/search-all-food/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Food search query. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "name": "Ava Chen",
      "results": [
        {}
      ],
      "totalResults": 1,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `name` | string |  |
| `results` | array<object> |  |
| `totalResults` | number |  |
| `type` | string |  |

## Native endpoint

Through the native Spoonacular Food API, this operation is `GET /food/search` (base URL `https://api.spoonacular.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-all-food.md) for the provider-specific parameters and requirements.

