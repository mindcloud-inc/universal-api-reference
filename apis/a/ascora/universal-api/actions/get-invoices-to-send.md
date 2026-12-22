# Ascora: Get Invoices To Send

Retrieves customer invoices ready to send from Ascora.

```
POST https://connect.mindcloud.co/v2/universal/apps/ascora/actions/get-invoices-to-send/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ascora `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ascora/actions/get-invoices-to-send/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "priorToDate": "2026-05-07T12:00:00.000Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ascora/actions/get-invoices-to-send/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "priorToDate": "2026-05-07T12:00:00.000Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `includeCustomerCustomFields` | boolean | no | Set to true to include custom fields for the related Billing Customer. |
| `includeInvoiceCustomFields` | boolean | no | Set to true to include custom fields for the related Invoice. |
| `includeJobCustomFields` | boolean | no | Set to true to include custom fields for the related Job. |
| `priorToDate` | date | yes | Only invoices that are dated prior to this date will be included. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Ascora API returns.

## Native endpoint

Through the native Ascora API, this operation is `GET /Accounting/GetInvoicesToSend` (base URL `https://api.ascora.com.au`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-invoices-to-send.md) for the provider-specific parameters and requirements.

