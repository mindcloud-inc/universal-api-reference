# 4HSE: List Session Subscriptions

Retrieves session subscriptions from 4HSE.

```
POST https://connect.mindcloud.co/v2/universal/apps/hSE/actions/list-session-subscriptions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 4HSE `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hSE/actions/list-session-subscriptions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hSE/actions/list-session-subscriptions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "actionSessionId": "string",
      "actionSessionSubscriptionId": "string",
      "actionSubscriptionId": "string",
      "certificateId": "string",
      "dateBegin": "2026-05-07T12:00:00.000Z",
      "dateExpire": "2026-05-07T12:00:00.000Z",
      "done": 1,
      "permission": "string",
      "subscriberId": "string",
      "subscriberName": "Ava Chen",
      "subscriberType": "string",
      "warning": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actionSessionId` | string | Action session identifier |
| `actionSessionSubscriptionId` | string | Action session subscription identifier |
| `actionSubscriptionId` | string | Action subscription identifier |
| `certificateId` | string | Certificate identifier |
| `dateBegin` | date | Start date |
| `dateExpire` | date | Expiry date |
| `done` | number | Completion flag |
| `permission` | string | Permission level |
| `subscriberId` | string | Subscribed resource identifier |
| `subscriberName` | string | Subscribed resource name |
| `subscriberType` | string | Subscribed resource type |
| `warning` | number | Warning flag |

## Native endpoint

Through the native 4HSE API, this operation is `POST /v2/action-session-subscription/index` (base URL `https://service.4hse.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-session-subscriptions.md) for the provider-specific parameters and requirements.

