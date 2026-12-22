# IRIS KashFlow: List Recent Invoices



```
POST https://connect.mindcloud.co/v2/universal/apps/iRISKashFlow/actions/list-recent-invoices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IRIS KashFlow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iRISKashFlow/actions/list-recent-invoices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "numberOfInvoices": "10"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iRISKashFlow/actions/list-recent-invoices/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "numberOfInvoices": "10"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `numberOfInvoices` | number | yes | How many recent invoices to return. Default: `10`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amountPaid": "string",
      "cISRCNetAmount": "string",
      "cISRCVatAmount": "string",
      "customerID": "string",
      "dueDate": "string",
      "exchangeRate": "string",
      "invoiceDate": "string",
      "invoiceDBID": "string",
      "invoiceNumber": "string",
      "isCISReverseCharge": "string",
      "lines": "string",
      "netAmount": "string",
      "paid": "string",
      "projectID": "string",
      "readableString": "string",
      "suppressTotal": "string",
      "useCustomDeliveryAddress": "string",
      "vATAmount": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amountPaid` | string |  |
| `cISRCNetAmount` | string |  |
| `cISRCVatAmount` | string |  |
| `customerID` | string |  |
| `dueDate` | string |  |
| `exchangeRate` | string |  |
| `invoiceDate` | string |  |
| `invoiceDBID` | string |  |
| `invoiceNumber` | string |  |
| `isCISReverseCharge` | string |  |
| `lines` | string |  |
| `netAmount` | string |  |
| `paid` | string |  |
| `projectID` | string |  |
| `readableString` | string |  |
| `suppressTotal` | string |  |
| `useCustomDeliveryAddress` | string |  |
| `vATAmount` | string |  |

## Native endpoint

Through the native IRIS KashFlow API, this operation is `POST /api/service.asmx` (base URL `https://securedwebapp.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-recent-invoices.md) for the provider-specific parameters and requirements.

