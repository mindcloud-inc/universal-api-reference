# Stax: Get Team Summary

Retrieves team summary statistics from Stax.

```
POST https://connect.mindcloud.co/v2/universal/apps/stax/actions/get-team-summary/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stax `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stax/actions/get-team-summary/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stax/actions/get-team-summary/run', {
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
      "cachedAt": "string",
      "customerCount": 1,
      "hasAch": true,
      "hasHostedPaymentsTransactions": true,
      "invoiceCount": 1,
      "rateType": "string",
      "scheduledInvoiceCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cachedAt` | string | Cache timestamp. |
| `customerCount` | number | Number of customers. |
| `hasAch` | boolean | Whether ACH is enabled. |
| `hasHostedPaymentsTransactions` | boolean | Whether hosted payments transactions exist. |
| `invoiceCount` | number | Number of invoices. |
| `rateType` | string | Gateway rate type. |
| `scheduledInvoiceCount` | number | Number of scheduled invoices. |

## Native endpoint

Through the native Stax API, this operation is `GET /query/statistics/teamSummary` (base URL `https://apiprod.fattlabs.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-team-summary.md) for the provider-specific parameters and requirements.

