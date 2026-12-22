# FreshBooks: List Expense Categories

Retrieves expense categories from FreshBooks for an account.

```
POST https://connect.mindcloud.co/v2/universal/apps/freshBooks/actions/list-expense-categories/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FreshBooks `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freshBooks/actions/list-expense-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/freshBooks/actions/list-expense-categories/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | string | yes | FreshBooks account ID from the authenticated business context. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "categoryid": 1,
      "createdAt": "string",
      "id": 1,
      "isCogs": true,
      "isEditable": true,
      "parentid": 1,
      "transactionPosted": true,
      "updatedAt": "string",
      "visState": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string |  |
| `categoryid` | number |  |
| `createdAt` | string |  |
| `id` | number |  |
| `isCogs` | boolean |  |
| `isEditable` | boolean |  |
| `parentid` | number |  |
| `transactionPosted` | boolean |  |
| `updatedAt` | string |  |
| `visState` | number |  |

## Native endpoint

Through the native FreshBooks API, this operation is `GET /accounting/account/:accountId/expenses/categories` (base URL `https://api.freshbooks.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-expense-categories.md) for the provider-specific parameters and requirements.

