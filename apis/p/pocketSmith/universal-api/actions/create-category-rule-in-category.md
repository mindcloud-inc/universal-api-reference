# PocketSmith: Create Category Rule In Category

Creates a category rule for a PocketSmith category.

```
POST https://connect.mindcloud.co/v2/universal/apps/pocketSmith/actions/create-category-rule-in-category/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PocketSmith `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pocketSmith/actions/create-category-rule-in-category/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "categoryId": 1,
    "payeeMatches": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pocketSmith/actions/create-category-rule-in-category/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "categoryId": 1,
      "payeeMatches": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `categoryId` | number | yes | The unique identifier of the PocketSmith category. |
| `payeeMatches` | string | yes | The keyword or keywords to match the transaction payees. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native PocketSmith API returns.

## Native endpoint

Through the native PocketSmith API, this operation is `POST /categories/:id/category_rules` (base URL `https://api.pocketsmith.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-category-rule-in-category.md) for the provider-specific parameters and requirements.

