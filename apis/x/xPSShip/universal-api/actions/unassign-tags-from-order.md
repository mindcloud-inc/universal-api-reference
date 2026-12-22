# XPS Ship: Unassign Tags from Order

Unassigns tags from an order in XPS Ship.

```
POST https://connect.mindcloud.co/v2/universal/apps/xPSShip/actions/unassign-tags-from-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a XPS Ship `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xPSShip/actions/unassign-tags-from-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "integrationId": "string",
    "orderId": "string",
    "tagIds": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xPSShip/actions/unassign-tags-from-order/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "integrationId": "string",
      "orderId": "string",
      "tagIds": "string"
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
| `orderId` | string | yes | Order ID to untag. |
| `tagIds` | list<string> | yes | Array of tag IDs to unassign from the order. Accepts multiple values as an array. |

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
| `ok` | boolean | True when tags were unassigned. |

## Native endpoint

Through the native XPS Ship API, this operation is `POST /restapi/v1/customers/:customerId/integrations/:integrationId/orders/:orderId/unassign-tags` (base URL `https://xpsshipper.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/unassign-tags-from-order.md) for the provider-specific parameters and requirements.

