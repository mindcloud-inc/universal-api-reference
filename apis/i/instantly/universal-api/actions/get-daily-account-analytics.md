# Instantly: Get Daily Account Analytics

Get analytics for the specified sender accounts. Useful for tracking daily sending activity across your accounts.

```
POST https://connect.mindcloud.co/v2/universal/apps/instantly/actions/get-daily-account-analytics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Instantly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instantly/actions/get-daily-account-analytics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instantly/actions/get-daily-account-analytics/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `startDate` | date | no | Start date for the analytics period, YYYY-MM-DD. |
| `endDate` | date | no | End date for the analytics period, YYYY-MM-DD. |
| `emails[]` | array<string> | no | Email accounts to filter by. Accepts multiple values as an array. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bounced": 1,
      "date": "string",
      "email_account": "ava@example.com",
      "sent": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bounced` | number | Bounced count. |
| `date` | string | Analytics date. |
| `email_account` | string | Email account. |
| `sent` | number | Sent count. |

## Native endpoint

Through the native Instantly API, this operation is `GET /api/v2/accounts/analytics/daily` (base URL `https://api.instantly.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-daily-account-analytics.md) for the provider-specific parameters and requirements.

