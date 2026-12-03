# ServiceTitan: Mark Invoice as Exported

Update Invoice record.

```
PUT https://connect.mindcloud.co/v1/universal/servicetitan/latest/actions/mark-invoice-as-exported
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a ServiceTitan `connectionId` ([setup](../authentication.md)).

## Example request

```bash
curl -X PUT "https://connect.mindcloud.co/v1/universal/servicetitan/latest/actions/mark-invoice-as-exported" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "$CONNECTION_ID",
  "data[]": [
    {}
  ]
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v1/universal/servicetitan/latest/actions/mark-invoice-as-exported', {
  method: 'PUT',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    "data[]": [{}]
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments are sent as JSON body fields ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `data[]` | array<object> | yes | [ { "invoiceId": 0, "externalId": "string", "externalMessage": "string" } ] |

## Response

```json
{
  "success": true,
  "data": [
    {
      "errorMessage": "string",
      "invoiceId": 1,
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `errorMessage` | string | Error for a failed invoice, or null on success. |
| `invoiceId` | number | ServiceTitan invoice ID. |
| `success` | boolean | Whether ServiceTitan marked the invoice as exported. |

## Native endpoint

Through the native ServiceTitan API, this operation is `POST accounting/v2/tenant/{{credentials.tenant}}/invoices/markasexported` (base URL `https://{{credentials.baseUrl}}/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/mark-invoice-as-exported.md) for the provider-specific parameters and requirements.

