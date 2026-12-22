# Cloudprinter.com: Get Order Info

Retrieves order details from Cloudprinter.com.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudprintercom/actions/get-order-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloudprinter.com `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudprintercom/actions/get-order-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "reference": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudprintercom/actions/get-order-info/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "reference": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `reference` | string | yes | Client order reference. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addresses": [
        [
          {}
        ]
      ],
      "email": "ava@example.com",
      "is_cancelable": true,
      "items": [
        [
          {}
        ]
      ],
      "order_date": "string",
      "reference": "string",
      "state": 1,
      "state_code": "string",
      "status_logs": [
        [
          {}
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addresses[]` | array<object> |  |
| `addresses[].city` | string |  |
| `addresses[].country` | string |  |
| `addresses[].email` | string |  |
| `addresses[].firstname` | string |  |
| `addresses[].lastname` | string |  |
| `addresses[].phone` | string |  |
| `addresses[].state` | string |  |
| `addresses[].street1` | string |  |
| `addresses[].type` | string |  |
| `addresses[].zip` | string |  |
| `email` | string |  |
| `is_cancelable` | boolean |  |
| `items[]` | array<object> |  |
| `items[].count` | number |  |
| `items[].files[]` | array<object> |  |
| `items[].files[].format` | string |  |
| `items[].files[].md5sum` | string |  |
| `items[].files[].type` | string |  |
| `items[].files[].url` | string |  |
| `items[].is_reordable` | boolean |  |
| `items[].name` | string |  |
| `items[].options[]` | array<object> |  |
| `items[].product_reference` | string |  |
| `items[].reference` | string |  |
| `items[].shipping_option` | string |  |
| `items[].shipping_option_reference` | string |  |
| `items[].state` | number |  |
| `items[].state_code` | string |  |
| `items[].title` | string |  |
| `items[].type` | string |  |
| `order_date` | string |  |
| `reference` | string |  |
| `state` | number |  |
| `state_code` | string |  |
| `status_logs[]` | array<object> |  |
| `status_logs[].create_date` | string |  |
| `status_logs[].reference` | string |  |
| `status_logs[].state` | number |  |

## Native endpoint

Through the native Cloudprinter.com API, this operation is `POST /cloudcore/1.0/orders/info` (base URL `https://api.cloudprinter.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-order-info.md) for the provider-specific parameters and requirements.

