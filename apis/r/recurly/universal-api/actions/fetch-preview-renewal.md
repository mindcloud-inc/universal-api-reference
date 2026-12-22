# Recurly: Fetch Preview Renewal



```
POST https://connect.mindcloud.co/v2/universal/apps/recurly/actions/fetch-preview-renewal/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Recurly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recurly/actions/fetch-preview-renewal/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "subscriptionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/recurly/actions/fetch-preview-renewal/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "subscriptionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `subscriptionId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "chargeInvoice": {},
      "creditInvoices": [
        {}
      ],
      "object": "string",
      "verificationTransactions": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `chargeInvoice` | object |  |
| `creditInvoices` | array<object> |  |
| `object` | string |  |
| `verificationTransactions` | array<object> |  |

## Native endpoint

Through the native Recurly API, this operation is `GET /subscriptions/:subscription_id/preview_renewal` (base URL `https://v3.recurly.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fetch-preview-renewal.md) for the provider-specific parameters and requirements.

