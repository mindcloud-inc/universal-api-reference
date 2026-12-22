# Boomlify: Get Account Usage

Retrieves API usage statistics from Boomlify.

```
POST https://connect.mindcloud.co/v2/universal/apps/boomlify/actions/get-account-usage/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Boomlify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/boomlify/actions/get-account-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/boomlify/actions/get-account-usage/run', {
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
      "account": {
        "email": "ava@example.com",
        "tier": "string"
      },
      "credit_info": {
        "available_credits": 1,
        "paid_balance": 1,
        "tier": "string"
      },
      "meta": {
        "request_time": "2026-05-07T12:00:00.000Z"
      },
      "success": true,
      "usage_stats": {
        "history": [
          {}
        ],
        "summary": {
          "total_credits_used": 1,
          "total_emails_created": 1
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account` | object |  |
| `account.email` | string |  |
| `account.tier` | string |  |
| `credit_info` | object |  |
| `credit_info.available_credits` | number |  |
| `credit_info.paid_balance` | number |  |
| `credit_info.tier` | string |  |
| `meta` | object |  |
| `meta.request_time` | date |  |
| `success` | boolean |  |
| `usage_stats` | object |  |
| `usage_stats.history` | array<object> |  |
| `usage_stats.summary` | object |  |
| `usage_stats.summary.total_credits_used` | number |  |
| `usage_stats.summary.total_emails_created` | number |  |

## Native endpoint

Through the native Boomlify API, this operation is `GET /api/v1/account/usage` (base URL `https://v1.boomlify.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account-usage.md) for the provider-specific parameters and requirements.

