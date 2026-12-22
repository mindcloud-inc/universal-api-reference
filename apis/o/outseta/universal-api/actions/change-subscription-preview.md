# Outseta: Change Subscription Preview

Retrieves a subscription change preview from Outseta.

```
POST https://connect.mindcloud.co/v2/universal/apps/outseta/actions/change-subscription-preview/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Outseta `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/outseta/actions/change-subscription-preview/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "subscriptionUid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/outseta/actions/change-subscription-preview/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "subscriptionUid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `subscriptionUid` | string | yes |  |
| `plan.uid` | string | no |  |
| `billingRenewalTerm` | number | no |  |
| `account.uid` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Amount": 1,
      "AmountOutstanding": 1,
      "BillingInvoiceStatus": 1,
      "Created": "string",
      "InvoiceDate": "string",
      "Number": 1,
      "Uid": "string",
      "Updated": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Amount` | number |  |
| `AmountOutstanding` | number |  |
| `BillingInvoiceStatus` | number |  |
| `Created` | string |  |
| `InvoiceDate` | string |  |
| `Number` | number |  |
| `Uid` | string |  |
| `Updated` | string |  |

## Native endpoint

Through the native Outseta API, this operation is `PUT /billing/subscriptions/:subscriptionUid/changesubscriptionpreview` (base URL `https://{{credentials.subdomain}}.outseta.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/change-subscription-preview.md) for the provider-specific parameters and requirements.

