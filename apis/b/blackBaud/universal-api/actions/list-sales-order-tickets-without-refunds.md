# BlackBaud: List Sales Order Tickets Without Refunds



```
POST https://connect.mindcloud.co/v2/universal/apps/blackBaud/actions/list-sales-order-tickets-without-refunds/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BlackBaud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blackBaud/actions/list-sales-order-tickets-without-refunds/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "salesOrderId": "Sales order ID"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blackBaud/actions/list-sales-order-tickets-without-refunds/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "salesOrderId": "Sales order ID"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `salesOrderId` | string | yes | The Blackbaud sales order identifier. Example: `Sales order ID`. |
| `limit` | number | no | Maximum number of rows to return. Example: `100`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sessionKey` | string | no | Paging session key returned by Blackbaud for multi-page reads. |
| `infinitySession` | string | no | Blackbaud Infinity session identifier when required by the endpoint. |
| `moreRowsRangeKey` | string | no | Blackbaud cursor-like range key for additional rows. |
| `startRowIndex` | number | no | Row index to start returning results from. Example: `0`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native BlackBaud API returns.

## Native endpoint

Through the native BlackBaud API, this operation is `GET alt-slsmg/sales/:sales_order_id/tickets` (base URL `https://api.sky.blackbaud.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-sales-order-tickets-without-refunds.md) for the provider-specific parameters and requirements.

