# Google Ads: List Invoices

Retrieves invoices from your Google Ads account.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/list-invoices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Ads `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/list-invoices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "1234567890",
    "billingSetup": "customers/1234567890/billingSetups/1111111111",
    "issueYear": "2026",
    "issueMonth": "MARCH"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/list-invoices/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": "1234567890",
      "billingSetup": "customers/1234567890/billingSetups/1111111111",
      "issueYear": "2026",
      "issueMonth": "MARCH"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | list | yes | Customer ID that owns the Google Ads resources (without dashes). Example: `1234567890`. |
| `billingSetup` | string | yes | Billing setup resource name, for example customers/1234567890/billingSetups/1111111111. Example: `customers/1234567890/billingSetups/1111111111`. |
| `issueYear` | number | yes | Invoice issue year (YYYY). Example: `2026`. |
| `issueMonth` | string | yes | Invoice issue month enum value, for example JANUARY or MARCH. Example: `MARCH`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "invoices": [
        {
          "billingSetup": "string",
          "currencyCode": "string",
          "id": "string",
          "issueDate": "string",
          "pdfUrl": "https://example.com"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `invoices[].billingSetup` | string | Billing setup resource name associated with the invoice. |
| `invoices[].currencyCode` | string | Currency code used for the invoice. |
| `invoices[].id` | string | Invoice identifier. |
| `invoices[].issueDate` | string | Invoice issue date. |
| `invoices[].pdfUrl` | string | PDF download URL for the invoice. |

## Native endpoint

Through the native Google Ads API, this operation is `GET v23/customers/:customerId/invoices` (base URL `https://googleads.googleapis.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-invoices.md) for the provider-specific parameters and requirements.

