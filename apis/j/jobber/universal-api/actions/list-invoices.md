# Jobber: List Invoices



```
POST https://connect.mindcloud.co/v2/universal/apps/jobber/actions/list-invoices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Jobber `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jobber/actions/list-invoices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jobber/actions/list-invoices/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `columns` | string | no | Select the Jobber invoice fields to return. Default: `["id","invoiceNumber","invoiceStatus","subject","message","createdAt","updatedAt","dueDate","issuedDate","receivedDate","jobberWebUri","client.id","client.name","client.firstName","client.lastName"]`. |
| `createdAfter` | date | no | Only return invoices created after this timestamp (ISO 8601). Maps to filter.createdAt.after on the Jobber invoices query. Example: `2026-04-01T00:00:00.000Z`. |
| `createdBefore` | date | no | Only return invoices created before this timestamp (ISO 8601). Maps to filter.createdAt.before on the Jobber invoices query. |
| `clientId` | string | no | Only return invoices for the specified Jobber client id. |
| `invoiceNumber` | string | no | Only return the invoice matching the specified invoice number. |
| `status` | string | no | Only return invoices with the specified Jobber invoice status. |
| `excludeOrigin` | string | no | Exclude invoices with one or more of the specified Jobber invoice origins. Accepts multiple values as an array. |
| `updatedAfter` | date | no | Only return invoices updated after this timestamp (ISO 8601). Maps to filter.updatedAt.after on the Jobber invoices query. Example: `2026-04-01T00:00:00.000Z`. |
| `updatedBefore` | date | no | Only return invoices updated before this timestamp (ISO 8601). Maps to filter.updatedAt.before on the Jobber invoices query. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Jobber API returns.

## Native endpoint

Through the native Jobber API, this operation is `POST graphql` (base URL `https://api.getjobber.com/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-invoices.md) for the provider-specific parameters and requirements.

