# CocktailDB: Search Ingredients by Name



```
POST https://connect.mindcloud.co/v2/universal/apps/cocktailDB/actions/search-ingredients-by-name/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CocktailDB `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cocktailDB/actions/search-ingredients-by-name/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cocktailDB/actions/search-ingredients-by-name/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Search ingredients by name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ingredients": [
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
| `ingredients` | array<object> | Provider response collection of ingredient records. |

## Native endpoint

Through the native CocktailDB API, this operation is `GET /search.php` (base URL `https://www.thecocktaildb.com/api/json/v1/{{credentials.apiKey}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-ingredients-by-name.md) for the provider-specific parameters and requirements.

