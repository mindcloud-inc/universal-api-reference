# PayTabs: Create Hosted Payment Page with Card Discounts Percent and Flat Amount



```
POST https://connect.mindcloud.co/v2/universal/apps/payTabs/actions/create-hosted-payment-page-with-card-discounts-percent-and-flat-amount/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PayTabs `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/payTabs/actions/create-hosted-payment-page-with-card-discounts-percent-and-flat-amount/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/payTabs/actions/create-hosted-payment-page-with-card-discounts-percent-and-flat-amount/run', {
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
      "cartId": "string",
      "message": "string",
      "redirectUrl": "https://example.com",
      "tranRef": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cartId` | string |  |
| `message` | string |  |
| `redirectUrl` | string |  |
| `tranRef` | string |  |

## Native endpoint

Through the native PayTabs API, this operation is `POST /payment/request` (base URL `{{credentials.apiBaseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-hosted-payment-page-with-card-discounts-percent-and-flat-amount.md) for the provider-specific parameters and requirements.

