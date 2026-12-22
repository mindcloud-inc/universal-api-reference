# Spoki: List Campaigns

Lists campaigns for the authenticated account, including status and delivery metrics.

```
POST https://connect.mindcloud.co/v2/universal/apps/spoki/actions/list-campaigns/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Spoki `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spoki/actions/list-campaigns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/spoki/actions/list-campaigns/run', {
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
      "automation": {},
      "automationCompleted": 1,
      "automationFailed": 1,
      "automationInteractedWith": 1,
      "automationStarted": 1,
      "automationValidFailed": 1,
      "contactsCount": 1,
      "createdDatetime": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "lists": [
        {}
      ],
      "messagesFailed": 1,
      "messagesRead": 1,
      "messagesReceived": 1,
      "messagesSent": 1,
      "name": "Ava Chen",
      "scheduledDatetime": "2026-05-07T12:00:00.000Z",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `automation` | object |  |
| `automationCompleted` | number |  |
| `automationFailed` | number |  |
| `automationInteractedWith` | number |  |
| `automationStarted` | number |  |
| `automationValidFailed` | number |  |
| `contactsCount` | number |  |
| `createdDatetime` | date |  |
| `id` | number |  |
| `lists` | array<object> |  |
| `messagesFailed` | number |  |
| `messagesRead` | number |  |
| `messagesReceived` | number |  |
| `messagesSent` | number |  |
| `name` | string |  |
| `scheduledDatetime` | date |  |
| `status` | string |  |

## Native endpoint

Through the native Spoki API, this operation is `GET /campaigns/` (base URL `https://api.spoki.com/api/1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-campaigns.md) for the provider-specific parameters and requirements.

