# InvoiceBerry: Get Client



```
POST https://connect.mindcloud.co/v2/universal/apps/invoiceBerry/actions/get-client/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a InvoiceBerry `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/invoiceBerry/actions/get-client/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/invoiceBerry/actions/get-client/run', {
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
      "city": "string",
      "client_name": "Ava Chen",
      "contacts": [
        {}
      ],
      "country": "string",
      "country_iso": "string",
      "currency": "string",
      "fax": "string",
      "id": "string",
      "language": "string",
      "notes": "string",
      "phone": "string",
      "state": "string",
      "street1": "string",
      "street2": "string",
      "tax_name": "Ava Chen",
      "tax_number": "string",
      "zip_code": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `city` | string |  |
| `client_name` | string |  |
| `contacts` | array<object> |  |
| `country` | string |  |
| `country_iso` | string |  |
| `currency` | string |  |
| `fax` | string |  |
| `id` | string |  |
| `language` | string |  |
| `notes` | string |  |
| `phone` | string |  |
| `state` | string |  |
| `street1` | string |  |
| `street2` | string |  |
| `tax_name` | string |  |
| `tax_number` | string |  |
| `zip_code` | string |  |

## Native endpoint

Through the native InvoiceBerry API, this operation is `POST /api` (base URL `https://www.invoiceberry.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-client.md) for the provider-specific parameters and requirements.

