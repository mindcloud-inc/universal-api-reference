# Spoonacular Universal API Examples

These examples use the MindCloud API key and Spoonacular connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Analyze a Recipe Search Query

Analyzes a recipe search query in Spoonacular.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spoonacular/actions/analyze-a-recipe-search-query/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/spoonacular/actions/analyze-a-recipe-search-query/run', {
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

Example response:

```json
{
  "success": true,
  "data": [
    {
      "items": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [Analyze a Recipe Search Query action reference](actions/analyze-a-recipe-search-query.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/spoonacular/latest/actions/analyze-a-recipe-search-query).

## Add Custom Foods

Creates a custom food in Spoonacular.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spoonacular/actions/add-custom-foods/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "hash": "string",
    "requestBody": "string",
    "username": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/spoonacular/actions/add-custom-foods/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "hash": "string",
      "requestBody": "string",
      "username": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [
    {
      "result": {}
    }
  ],
  "meta": {}
}
```

See the full [Add Custom Foods action reference](actions/add-custom-foods.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/spoonacular/latest/actions/add-custom-foods).
