# Stockpilot: Create Category

Creates a new category in Stockpilot.

```
POST https://connect.mindcloud.co/v2/universal/apps/stockpilot/actions/create-category/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stockpilot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stockpilot/actions/create-category/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Audio"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stockpilot/actions/create-category/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Audio"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Category name Example: `Audio`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "product_category": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number | Stockpilot category ID |
| `product_category` | string | Category name |

## Native endpoint

Through the native Stockpilot API, this operation is `POST /categories/create` (base URL `https://api.stockpilot.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-category.md) for the provider-specific parameters and requirements.

