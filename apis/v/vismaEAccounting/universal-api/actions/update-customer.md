# Visma eAccounting: Update Customer

Updates an existing customer in Visma eAccounting.

```
POST https://connect.mindcloud.co/v2/universal/apps/vismaEAccounting/actions/update-customer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Visma eAccounting `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vismaEAccounting/actions/update-customer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vismaEAccounting/actions/update-customer/run', {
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
      "changedUtc": "2026-05-07T12:00:00.000Z",
      "currencyCode": "string",
      "customerNumber": "string",
      "emailAddress": "ava@example.com",
      "id": "string",
      "invoiceCity": "string",
      "invoicePostalCode": "string",
      "name": "Ava Chen",
      "vatNumber": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `changedUtc` | date |  |
| `currencyCode` | string |  |
| `customerNumber` | string |  |
| `emailAddress` | string |  |
| `id` | string |  |
| `invoiceCity` | string |  |
| `invoicePostalCode` | string |  |
| `name` | string |  |
| `vatNumber` | string |  |

## Native endpoint

Through the native Visma eAccounting API, this operation is `PUT /customers/{customerId}` (base URL `https://eaccountingapi.vismaonline.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-customer.md) for the provider-specific parameters and requirements.

