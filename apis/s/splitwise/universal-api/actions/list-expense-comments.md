# Splitwise: List Expense Comments

Retrieves comments for an expense in Splitwise.

```
POST https://connect.mindcloud.co/v2/universal/apps/splitwise/actions/list-expense-comments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Splitwise `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/splitwise/actions/list-expense-comments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "expenseId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/splitwise/actions/list-expense-comments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "expenseId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `expenseId` | number | yes | Splitwise expense ID whose comments should be returned. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "comments": [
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
| `comments` | array<object> | Comments for the requested Splitwise expense. |

## Native endpoint

Through the native Splitwise API, this operation is `GET /get_comments` (base URL `https://secure.splitwise.com/api/v3.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-expense-comments.md) for the provider-specific parameters and requirements.

