# Ramp: List Purchase Orders



```
POST https://connect.mindcloud.co/v2/universal/apps/ramp/actions/list-purchase-orders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ramp `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ramp/actions/list-purchase-orders/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ramp/actions/list-purchase-orders/run', {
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
| `creationSource` | list | no | Creation source of the purchase order. One of: `ACCOUNTING_PROVIDER`, `DEVELOPER_API`, `EXTERNAL_IMPORT`, `RAMP`. |
| `fromCreatedAt` | string | no | Filter for purchase orders that were requested after the given date. Use an ISO 8601 timestamp. |
| `toCreatedAt` | string | no | Filter for purchase orders that were requested before the given date. Use an ISO 8601 timestamp. |
| `externalId` | string | no | Filter purchase orders by exact external ID. |
| `remoteId` | string | no | Filter purchase orders by exact remote ID from the connected accounting provider. |
| `receiptStatus` | list | no | Receipt status of the purchase order. One of: `FULLY_RECEIVED`, `NOT_RECEIVED`, `OVER_RECEIVED`, `PARTIALLY_RECEIVED`. |
| `entityId` | string | no | Unique identifier for the associated business entity. Use a UUID. |
| `spendRequestId` | string | no | Unique identifier for the spend request associated with the purchase order. Use a UUID. |
| `threeWayMatchEnabled` | boolean | no | Whether three-way match is enabled for the purchase order. |
| `includeArchived` | boolean | no | Whether to include archived purchase orders. By default, include_archived is false. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Ramp API returns.

## Native endpoint

Through the native Ramp API, this operation is `GET purchase-orders` (base URL `https://{{credentials.environment}}/developer/v1/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-purchase-orders.md) for the provider-specific parameters and requirements.

