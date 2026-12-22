# Faraday: Get Current Account Billing

Retrieves current account billing details from Faraday.

```
POST https://connect.mindcloud.co/v2/universal/apps/faraday/actions/get-current-account-billing/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Faraday `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/faraday/actions/get-current-account-billing/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/faraday/actions/get-current-account-billing/run', {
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
      "invoices": [
        {}
      ],
      "payments": [
        {}
      ],
      "usages": [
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
| `invoices` | array<object> | Billing invoices. |
| `payments` | array<object> | Billing payments. |
| `usages` | array<object> | Usage line items. |

## Native endpoint

Through the native Faraday API, this operation is `GET /accounts/current/billing` (base URL `https://api.faraday.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-account-billing.md) for the provider-specific parameters and requirements.

