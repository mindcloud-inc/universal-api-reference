# Clockify: Update Expense Category

Updates an existing expense category in Clockify.

```
POST https://connect.mindcloud.co/v2/universal/apps/clockify/actions/update-expense-category/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clockify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clockify/actions/update-expense-category/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "string",
    "categoryId": "string",
    "name": "Example Name"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clockify/actions/update-expense-category/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": "string",
      "categoryId": "string",
      "name": "Example Name"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workspaceId` | list<string> | yes |  |
| `categoryId` | string<string> | yes |  |
| `name` | string | yes | Example: `Example Name`. |
| `hasUnitPrice` | boolean | no | Example: `true`. |
| `priceInCents` | number | no | Example: `100`. |
| `unit` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "hasUnitPrice": true,
      "id": "string",
      "name": "Ava Chen",
      "priceInCents": 1,
      "unit": "string",
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean |  |
| `hasUnitPrice` | boolean |  |
| `id` | string |  |
| `name` | string |  |
| `priceInCents` | number |  |
| `unit` | string |  |
| `workspaceId` | string |  |

## Native endpoint

Through the native Clockify API, this operation is `PUT workspaces/:workspaceId/expenses/categories/:categoryId` (base URL `https://api.clockify.me/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-expense-category.md) for the provider-specific parameters and requirements.

