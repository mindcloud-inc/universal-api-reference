# Rollbar: Configure PagerDuty Notifications

Updates PagerDuty notification settings in Rollbar.

```
POST https://connect.mindcloud.co/v2/universal/apps/rollbar/actions/configure-pager-duty-notifications/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rollbar `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rollbar/actions/configure-pager-duty-notifications/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "enabled": true,
    "serviceKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rollbar/actions/configure-pager-duty-notifications/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "enabled": true,
      "serviceKey": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `enabled` | boolean | yes | Enable PagerDuty notifications. |
| `serviceKey` | string | yes | PagerDuty service key. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "err": 1,
      "result": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `err` | number |  |
| `result` | object |  |

## Native endpoint

Through the native Rollbar API, this operation is `PUT /notifications/pagerduty` (base URL `https://api.rollbar.com/api/1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/configure-pager-duty-notifications.md) for the provider-specific parameters and requirements.

