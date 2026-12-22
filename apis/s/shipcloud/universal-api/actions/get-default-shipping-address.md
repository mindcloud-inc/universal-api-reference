# Shipcloud: Get Default Shipping Address

Retrieves the default shipping address from Shipcloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/shipcloud/actions/get-default-shipping-address/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shipcloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shipcloud/actions/get-default-shipping-address/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shipcloud/actions/get-default-shipping-address/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "care_of": "string",
      "city": "string",
      "company": "string",
      "country": "string",
      "email": "ava@example.com",
      "first_name": "Ava",
      "id": "string",
      "last_name": "Chen",
      "phone": "string",
      "state": "string",
      "street": "string",
      "street_no": "string",
      "zip_code": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `care_of` | string |  |
| `city` | string |  |
| `company` | string |  |
| `country` | string |  |
| `email` | string |  |
| `first_name` | string |  |
| `id` | string |  |
| `last_name` | string |  |
| `phone` | string |  |
| `state` | string |  |
| `street` | string |  |
| `street_no` | string |  |
| `zip_code` | string |  |

## Native endpoint

Through the native Shipcloud API, this operation is `GET /default_shipping_address` (base URL `https://api.shipcloud.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-default-shipping-address.md) for the provider-specific parameters and requirements.

