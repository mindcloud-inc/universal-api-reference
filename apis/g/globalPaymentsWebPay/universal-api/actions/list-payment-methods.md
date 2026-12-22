# Global Payments WebPay: List Payment Methods

Retrieves payment methods from Global Payments WebPay.

```
POST https://connect.mindcloud.co/v2/universal/apps/globalPaymentsWebPay/actions/list-payment-methods/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Global Payments WebPay `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/globalPaymentsWebPay/actions/list-payment-methods/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/globalPaymentsWebPay/actions/list-payment-methods/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "current_page_size": 1,
      "paging": {
        "page": 1,
        "page_size": 1
      },
      "payment_methods": [
        {
          "id": "string",
          "name": "Ava Chen",
          "reference": "string",
          "status": "string"
        }
      ],
      "total_record_count": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `current_page_size` | number |  |
| `paging.page` | number |  |
| `paging.page_size` | number |  |
| `payment_methods[].id` | string |  |
| `payment_methods[].name` | string |  |
| `payment_methods[].reference` | string |  |
| `payment_methods[].status` | string |  |
| `total_record_count` | number |  |

## Native endpoint

Through the native Global Payments WebPay API, this operation is `GET /payment-methods` (base URL `https://apis.globalpay.com/ucp`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-payment-methods.md) for the provider-specific parameters and requirements.

