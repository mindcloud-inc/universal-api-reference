# Routee: Get your account transactions

Retrieves your current Routee account transactions.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/get-your-account-transactions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/get-your-account-transactions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "from": "2026-05-07T12:00:00.000Z",
    "to": "2026-05-07T12:00:00.000Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/get-your-account-transactions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "from": "2026-05-07T12:00:00.000Z",
      "to": "2026-05-07T12:00:00.000Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | date | yes | [ISO-8601](https://en.wikipedia.org/wiki/ISO_8601) date-time format |
| `to` | date | yes | [ISO-8601](https://en.wikipedia.org/wiki/ISO_8601) date-time format |
| `page` | number | no | The page number to retrieve, default value is 0 (meaning the first page). |
| `size` | number | no | The number of items to retrieve |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": [
        [
          {}
        ]
      ],
      "first": true,
      "last": true,
      "number": 1,
      "numberOfElements": 1,
      "size": 1,
      "totalElements": 1,
      "totalPages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content[]` | array<object> |  |
| `content[].actions[]` | array<object> |  |
| `content[].actions[].amount` | string |  |
| `content[].actions[].balanceAfter` | string |  |
| `content[].actions[].balanceBefore` | string |  |
| `content[].actions[].date` | string |  |
| `content[].actions[].id` | string |  |
| `content[].actions[].status` | string |  |
| `content[].actions[].type` | string |  |
| `content[].amount` | string |  |
| `content[].balanceAfter` | string |  |
| `content[].balanceBefore` | string |  |
| `content[].date` | string |  |
| `content[].id` | string |  |
| `content[].source` | string |  |
| `content[].status` | string |  |
| `content[].transactionType` | string |  |
| `first` | boolean |  |
| `last` | boolean |  |
| `number` | number |  |
| `numberOfElements` | number |  |
| `size` | number |  |
| `totalElements` | number |  |
| `totalPages` | number |  |

## Native endpoint

Through the native Routee API, this operation is `GET /accounts/me/transactions` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-your-account-transactions.md) for the provider-specific parameters and requirements.

