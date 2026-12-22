# SureCart: List Checkouts



```
POST https://connect.mindcloud.co/v2/universal/apps/sureCart/actions/list-checkouts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SureCart `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sureCart/actions/list-checkouts/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sureCart/actions/list-checkouts/run', {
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
      "amountDue": 1,
      "createdAt": 1,
      "currency": "string",
      "customer": "string",
      "email": "ava@example.com",
      "id": "string",
      "inheritedEmail": "ava@example.com",
      "inheritedName": "Ava Chen",
      "liveMode": true,
      "object": "string",
      "order": "string",
      "paymentMethodRequired": true,
      "portalUrl": "https://example.com",
      "remainingAmountDue": 1,
      "shippingEnabled": true,
      "status": "string",
      "subtotalAmount": 1,
      "taxAmount": 1,
      "taxEnabled": true,
      "totalAmount": 1,
      "totalSavingsAmount": 1,
      "updatedAt": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amountDue` | number |  |
| `createdAt` | number |  |
| `currency` | string |  |
| `customer` | string |  |
| `email` | string |  |
| `id` | string |  |
| `inheritedEmail` | string |  |
| `inheritedName` | string |  |
| `liveMode` | boolean |  |
| `object` | string |  |
| `order` | string |  |
| `paymentMethodRequired` | boolean |  |
| `portalUrl` | string |  |
| `remainingAmountDue` | number |  |
| `shippingEnabled` | boolean |  |
| `status` | string |  |
| `subtotalAmount` | number |  |
| `taxAmount` | number |  |
| `taxEnabled` | boolean |  |
| `totalAmount` | number |  |
| `totalSavingsAmount` | number |  |
| `updatedAt` | number |  |

## Native endpoint

Through the native SureCart API, this operation is `GET v1/checkouts` (base URL `https://api.surecart.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-checkouts.md) for the provider-specific parameters and requirements.

