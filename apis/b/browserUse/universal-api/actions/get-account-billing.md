# Browser Use: Get Account Billing

Retrieves account billing details from Browser Use.

```
POST https://connect.mindcloud.co/v2/universal/apps/browserUse/actions/get-account-billing/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Browser Use `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/browserUse/actions/get-account-billing/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/browserUse/actions/get-account-billing/run', {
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
      "additionalCreditsBalanceUsd": 1,
      "monthlyCreditsBalanceUsd": 1,
      "name": "Ava Chen",
      "planInfo": {},
      "projectId": "string",
      "rateLimit": 1,
      "totalCreditsBalanceUsd": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `additionalCreditsBalanceUsd` | number | Additional top-up credit balance in USD |
| `monthlyCreditsBalanceUsd` | number | Monthly subscription credit balance in USD |
| `name` | string | Account user name, when available |
| `planInfo` | object | Plan information |
| `projectId` | string | Browser Use project ID |
| `rateLimit` | number | Account rate limit |
| `totalCreditsBalanceUsd` | number | Total credit balance in USD |

## Native endpoint

Through the native Browser Use API, this operation is `GET /billing/account` (base URL `https://api.browser-use.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account-billing.md) for the provider-specific parameters and requirements.

