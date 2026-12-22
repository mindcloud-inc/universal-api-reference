# XPS Ship: Delete Order

Deletes an existing order from XPS Ship.

```
POST https://connect.mindcloud.co/v2/universal/apps/xPSShip/actions/delete-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a XPS Ship `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xPSShip/actions/delete-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "integrationId": "string",
    "orderId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xPSShip/actions/delete-order/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "integrationId": "string",
      "orderId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `integrationId` | string | yes | XPS Ship REST API integration ID. |
| `orderId` | string | yes | Unique order ID to delete. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ok": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ok` | boolean | True when the order was deleted. |

## Native endpoint

Through the native XPS Ship API, this operation is `DELETE /restapi/v1/customers/:customerId/integrations/:integrationId/orders/:orderId` (base URL `https://xpsshipper.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-order.md) for the provider-specific parameters and requirements.

