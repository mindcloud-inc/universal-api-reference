# Visma eAccounting: Send Customer Invoice Email

Sends a customer invoice email from Visma eAccounting.

```
POST https://connect.mindcloud.co/v2/universal/apps/vismaEAccounting/actions/send-customer-invoice-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Visma eAccounting `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vismaEAccounting/actions/send-customer-invoice-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vismaEAccounting/actions/send-customer-invoice-email/run', {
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

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Visma eAccounting API returns.

## Native endpoint

Through the native Visma eAccounting API, this operation is `POST /customerinvoices/{invoiceId}/email` (base URL `https://eaccountingapi.vismaonline.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-customer-invoice-email.md) for the provider-specific parameters and requirements.

