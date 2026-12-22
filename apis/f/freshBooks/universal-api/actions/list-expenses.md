# FreshBooks: List Expenses

Retrieves expenses from FreshBooks for an account.

```
POST https://connect.mindcloud.co/v2/universal/apps/freshBooks/actions/list-expenses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FreshBooks `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freshBooks/actions/list-expenses/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/freshBooks/actions/list-expenses/run', {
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
| `accountId` | string | yes | FreshBooks accounting account ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountingSystemid": "string",
      "amount": {},
      "billable": true,
      "categoryid": 1,
      "clientid": 1,
      "date": "string",
      "expenseid": 1,
      "hasReceipt": true,
      "id": 1,
      "invoiceid": 1,
      "isCogs": true,
      "markupPercent": "string",
      "notes": "string",
      "projectid": 1,
      "staffid": 1,
      "status": 1,
      "updated": "string",
      "visState": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountingSystemid` | string |  |
| `amount` | object |  |
| `billable` | boolean |  |
| `categoryid` | number |  |
| `clientid` | number |  |
| `date` | string |  |
| `expenseid` | number |  |
| `hasReceipt` | boolean |  |
| `id` | number |  |
| `invoiceid` | number |  |
| `isCogs` | boolean |  |
| `markupPercent` | string |  |
| `notes` | string |  |
| `projectid` | number |  |
| `staffid` | number |  |
| `status` | number |  |
| `updated` | string |  |
| `visState` | number |  |

## Native endpoint

Through the native FreshBooks API, this operation is `GET /accounting/account/:accountId/expenses/expenses` (base URL `https://api.freshbooks.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-expenses.md) for the provider-specific parameters and requirements.

