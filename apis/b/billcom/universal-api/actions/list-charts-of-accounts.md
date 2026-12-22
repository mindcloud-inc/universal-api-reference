# BILL Payables & Receivables: List Charts of Accounts

Retrieves chart of accounts from Bill.com.

```
POST https://connect.mindcloud.co/v2/universal/apps/billcom/actions/list-charts-of-accounts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BILL Payables & Receivables `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/billcom/actions/list-charts-of-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/billcom/actions/list-charts-of-accounts/run', {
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
| `filters[]` | array | no |  |
| `filters[].field` | string | no |  |
| `filters[].comparison` | list | no |  |
| `filters[].value` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native BILL Payables & Receivables API returns.

## Native endpoint

Through the native BILL Payables & Receivables API, this operation is `POST List/ChartOfAccount.json` (base URL `https://api.bill.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-charts-of-accounts.md) for the provider-specific parameters and requirements.

