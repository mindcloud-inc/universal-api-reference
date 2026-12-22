# Walmart: Get Item Associations

Retrieve Shipping Templates and Fulfillment Centers associated with your item SKUs.

```
POST https://connect.mindcloud.co/v2/universal/apps/walmart/actions/get-item-associations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Walmart `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/walmart/actions/get-item-associations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/walmart/actions/get-item-associations/run', {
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
| `items[]` | array<object> | no | List of items whose associations need to be fetched. The list should not exceed 50 items per request. |
| `items[].sku` | string | no | An arbitrary alphanumeric unique ID, specified by the seller, which identifies each item. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "associations": [
        {
          "shipNode": "string",
          "shipNodeName": "Ava Chen",
          "shippingTemplate": {
            "id": "string",
            "name": "Ava Chen",
            "type": "string"
          }
        }
      ],
      "sku": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `associations[].shipNode` | string |  |
| `associations[].shipNodeName` | string |  |
| `associations[].shippingTemplate.id` | string |  |
| `associations[].shippingTemplate.name` | string |  |
| `associations[].shippingTemplate.type` | string |  |
| `sku` | string |  |

## Native endpoint

Through the native Walmart API, this operation is `POST /v3/items/associations` (base URL `https://{{credentials.environment}}.walmartapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-item-associations.md) for the provider-specific parameters and requirements.

