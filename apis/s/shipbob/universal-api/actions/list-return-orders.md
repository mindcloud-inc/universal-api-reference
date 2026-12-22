# ShipBob: List Return Orders



```
POST https://connect.mindcloud.co/v2/universal/apps/shipbob/actions/list-return-orders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ShipBob `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shipbob/actions/list-return-orders/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shipbob/actions/list-return-orders/run', {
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
| `ids` | string | no | Comma-separated return order IDs. Accepts multiple values in one string, delimited by `,`. Example: `123,456,789`. |
| `referenceIds` | string | no | Comma-separated return reference IDs or RMA numbers. Accepts multiple values in one string, delimited by `,`. Example: `RMA-1001,RMA-1002`. |
| `status` | list<string> | no | One or more return statuses: AwaitingArrival, Arrived, Processing, Completed, or Cancelled. One of: `Arrived`, `AwaitingArrival`, `Cancelled`, `Completed`, `Processing`. Accepts multiple values in one string, delimited by `,`. |
| `trackingNumbers` | string | no | Comma-separated return tracking numbers. Accepts multiple values in one string, delimited by `,`. Example: `1Z9999W99999999999`. |
| `Limit` | number | no |  |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fulfillmentCenterIds` | list<number> | no | Comma-separated fulfillment center IDs. Accepts multiple values in one string, delimited by `,`. |
| `originalShipmentIds` | string | no | Comma-separated original shipment IDs. Accepts multiple values in one string, delimited by `,`. Example: `123456,123457`. |
| `inventoryIds` | list<number> | no | Comma-separated inventory IDs. Accepts multiple values in one string, delimited by `,`. |
| `startDate` | date | no | Return orders created on or after this ISO 8601 date and time. |
| `endDate` | date | no | Return orders created on or before this ISO 8601 date and time. |
| `returnTypes` | list<string> | no | Comma-separated return types, such as Regular or ReturnToSender. One of: `Regular`, `ReturnToSender`. Accepts multiple values in one string, delimited by `,`. |
| `returnActions` | list<string> | no | Comma-separated requested actions, such as Restock, Quarantine, or Dispose. One of: `Default`, `Dispose`, `Quarantine`, `Restock`. Accepts multiple values in one string, delimited by `,`. |
| `storeOrderIds` | string | no | Comma-separated store order IDs. Accepts multiple values in one string, delimited by `,`. Example: `ORDER-1001,ORDER-1002`. |
| `completedStartDate` | date | no | Return orders completed on or after this ISO 8601 date and time. |
| `completedEndDate` | date | no | Return orders completed on or before this ISO 8601 date and time. |
| `Cursor` | number | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "arrivedDate": "string",
      "awaitingArrivalDate": "string",
      "cancelledDate": {},
      "channel": {},
      "completedDate": "string",
      "customerName": {},
      "fulfillmentCenter": {
        "id": 1,
        "name": "Ava Chen"
      },
      "id": 1,
      "insertDate": "string",
      "inventory": [
        {
          "actionRequested": {
            "action": "string",
            "actionType": "string",
            "instructions": "string"
          },
          "actionTaken": [
            {
              "action": "string",
              "actionReason": {},
              "imageUrl": {},
              "quantityProcessed": 1
            }
          ],
          "barcodes": [
            "string"
          ],
          "id": 1,
          "lotInformation": {},
          "name": "Ava Chen",
          "quantity": 1,
          "sku": "string"
        }
      ],
      "invoice": {
        "amount": 1,
        "currencyCode": "string"
      },
      "originalShipmentId": 1,
      "processingDate": "string",
      "referenceId": "string",
      "returnType": "string",
      "shipmentTrackingNumber": "string",
      "status": "string",
      "statusHistory": [
        {
          "status": "string",
          "timestamp": "string"
        }
      ],
      "storeOrderId": "string",
      "trackingNumber": "string",
      "transactions": [
        {
          "amount": 1,
          "transactionType": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `arrivedDate` | string |  |
| `awaitingArrivalDate` | string |  |
| `cancelledDate` | object |  |
| `channel` | object |  |
| `completedDate` | string |  |
| `customerName` | object |  |
| `fulfillmentCenter.id` | number |  |
| `fulfillmentCenter.name` | string |  |
| `id` | number |  |
| `insertDate` | string |  |
| `inventory[].actionRequested.action` | string |  |
| `inventory[].actionRequested.actionType` | string |  |
| `inventory[].actionRequested.instructions` | string |  |
| `inventory[].actionTaken[].action` | string |  |
| `inventory[].actionTaken[].actionReason` | object |  |
| `inventory[].actionTaken[].imageUrl` | object |  |
| `inventory[].actionTaken[].quantityProcessed` | number |  |
| `inventory[].barcodes[]` | string |  |
| `inventory[].id` | number |  |
| `inventory[].lotInformation` | object |  |
| `inventory[].name` | string |  |
| `inventory[].quantity` | number |  |
| `inventory[].sku` | string |  |
| `invoice.amount` | number |  |
| `invoice.currencyCode` | string |  |
| `originalShipmentId` | number |  |
| `processingDate` | string |  |
| `referenceId` | string |  |
| `returnType` | string |  |
| `shipmentTrackingNumber` | string |  |
| `status` | string |  |
| `statusHistory[].status` | string |  |
| `statusHistory[].timestamp` | string |  |
| `storeOrderId` | string |  |
| `trackingNumber` | string |  |
| `transactions[].amount` | number |  |
| `transactions[].transactionType` | string |  |

## Native endpoint

Through the native ShipBob API, this operation is `GET 2026-07/return` (base URL `https://{{credentials.apiSubdomain}}.shipbob.com/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-return-orders.md) for the provider-specific parameters and requirements.

