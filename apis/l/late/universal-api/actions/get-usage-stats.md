# Late: Get Usage Stats



```
POST https://connect.mindcloud.co/v2/universal/apps/late/actions/get-usage-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Late `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/late/actions/get-usage-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/late/actions/get-usage-stats/run', {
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
      "autoUpgradeEnabled": true,
      "billingAnchorDay": 1,
      "billingPeriod": "string",
      "hasAccess": true,
      "isAppSumo": true,
      "isInvitedUser": true,
      "isRestrictedUser": true,
      "limits": {},
      "planName": "Ava Chen",
      "signupDate": "2026-05-07T12:00:00.000Z",
      "suspendedAt": "2026-05-07T12:00:00.000Z",
      "usage": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `autoUpgradeEnabled` | boolean | Whether automatic upgrades are enabled. |
| `billingAnchorDay` | number | Billing reset day of month. |
| `billingPeriod` | string | Billing cadence. |
| `hasAccess` | boolean | Whether the workspace can currently use the product. |
| `isAppSumo` | boolean | Whether the plan is AppSumo-based. |
| `isInvitedUser` | boolean | Whether the credential belongs to an invited user. |
| `isRestrictedUser` | boolean | Whether the user is restricted. |
| `limits` | object | Plan usage limits. |
| `planName` | string | Current plan name. |
| `signupDate` | date | Workspace signup timestamp. |
| `suspendedAt` | date | Suspension timestamp when present. |
| `usage` | object | Current usage counters. |

## Native endpoint

Through the native Late API, this operation is `GET /usage-stats` (base URL `https://zernio.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-usage-stats.md) for the provider-specific parameters and requirements.

