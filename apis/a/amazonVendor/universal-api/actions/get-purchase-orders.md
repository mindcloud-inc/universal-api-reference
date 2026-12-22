# Amazon Vendor: Get Purchase Orders



```
POST https://connect.mindcloud.co/v2/universal/apps/amazonVendor/actions/get-purchase-orders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Amazon Vendor `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/amazonVendor/actions/get-purchase-orders/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/amazonVendor/actions/get-purchase-orders/run', {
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
| `createdAfter` | date | no | Purchase orders that became available after this ISO-8601 timestamp. |
| `createdBefore` | date | no | Purchase orders that became available before this ISO-8601 timestamp. |
| `changedAfter` | date | no | Purchase orders that changed after this ISO-8601 timestamp. |
| `changedBefore` | date | no | Purchase orders that changed before this ISO-8601 timestamp. |
| `sortOrder` | list | no | Sort ascending or descending by purchase order creation date. One of: `ASC`, `DESC`. |
| `includeDetails` | boolean | no | When true, returns purchase orders with complete details. Otherwise, only purchase order numbers are returned. |
| `poItemState` | list | no | Current state of the purchase order item. Amazon documents Cancelled as the allowed value. One of: `Cancelled`. |
| `isPOChanged` | boolean | no | When true, returns purchase orders modified after placement. |
| `purchaseOrderState` | list | no | Filters purchase orders by purchase order state. One of: `Acknowledged`, `Closed`, `New`. |
| `orderingVendorCode` | string | no | Filters purchase orders by ordering vendor code matching sellingParty.partyId. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Amazon Vendor API returns.

## Native endpoint

Through the native Amazon Vendor API, this operation is `GET /vendor/orders/v1/purchaseOrders` (base URL `https://sellingpartnerapi-{{credentials.region}}.amazon.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-purchase-orders.md) for the provider-specific parameters and requirements.

