# Order Desk: List Inventory Items

Retrieves inventory items from Order Desk.

```
POST https://connect.mindcloud.co/v2/universal/apps/orderDesk/actions/list-inventory-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Order Desk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/orderDesk/actions/list-inventory-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/orderDesk/actions/list-inventory-items/run', {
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
| `code` | string | no | Filter inventory items by SKU code. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "executionTime": "string",
      "initialRecordsReturned": 1,
      "inventoryItems": [
        {}
      ],
      "recordsReturned": 1,
      "status": "string",
      "totalRecords": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `executionTime` | string |  |
| `initialRecordsReturned` | number |  |
| `inventoryItems` | array<object> |  |
| `recordsReturned` | number |  |
| `status` | string |  |
| `totalRecords` | string |  |

## Native endpoint

Through the native Order Desk API, this operation is `GET /inventory-items` (base URL `https://app.orderdesk.me/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-inventory-items.md) for the provider-specific parameters and requirements.

