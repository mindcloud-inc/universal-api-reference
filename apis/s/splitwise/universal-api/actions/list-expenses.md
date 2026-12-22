# Splitwise: List Expenses

Retrieves the current user's expenses from Splitwise.

```
POST https://connect.mindcloud.co/v2/universal/apps/splitwise/actions/list-expenses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Splitwise `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/splitwise/actions/list-expenses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/splitwise/actions/list-expenses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `datedAfter` | date | no | Only return expenses dated after this timestamp. |
| `datedBefore` | date | no | Only return expenses dated before this timestamp. |
| `friendId` | number | no | Only return expenses involving this Splitwise user. |
| `groupId` | number | no | Only return expenses in this Splitwise group. |
| `limit` | number | no | Maximum number of expenses to return. |
| `offset` | number | no | Number of expenses to skip before returning results. |
| `updatedAfter` | date | no | Only return expenses updated after this timestamp. |
| `updatedBefore` | date | no | Only return expenses updated before this timestamp. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "errors": {},
      "expenses": [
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
| `errors` | object | Provider-side expense query errors when present. |
| `expenses` | array<object> | Expenses visible to the current user. |

## Native endpoint

Through the native Splitwise API, this operation is `GET /get_expenses` (base URL `https://secure.splitwise.com/api/v3.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-expenses.md) for the provider-specific parameters and requirements.

