# SIGNL4: Get Team Alert Settings

Retrieves alert settings for a team from SIGNL4.

```
POST https://connect.mindcloud.co/v2/universal/apps/sIGNL4/actions/get-team-alert-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SIGNL4 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sIGNL4/actions/get-team-alert-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "teamId": "sample-team-id"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sIGNL4/actions/get-team-alert-settings/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "teamId": "sample-team-id"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `teamId` | string | yes | SIGNL4 team ID. Example: `sample-team-id`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "escEnabled": true,
      "escMode": 1,
      "filterAction": 1,
      "filterMode": 1,
      "notificationProfileOverrides": {
        "channel": 1,
        "delay": 1,
        "enabled": true
      },
      "notifyOnAlertStatus": 1,
      "optOut": 1,
      "overrideNotificationProfiles": true,
      "persNotInterval": 1,
      "persNotMode": 1,
      "responseMode": 1,
      "responseTime": 1,
      "signalingMode": 1,
      "tierResponseTime": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `escEnabled` | boolean |  |
| `escMode` | number |  |
| `filterAction` | number |  |
| `filterMode` | number |  |
| `notificationProfileOverrides` | array<object> |  |
| `notificationProfileOverrides.channel` | number |  |
| `notificationProfileOverrides.delay` | number |  |
| `notificationProfileOverrides.enabled` | boolean |  |
| `notifyOnAlertStatus` | number |  |
| `optOut` | number |  |
| `overrideNotificationProfiles` | boolean |  |
| `persNotInterval` | number |  |
| `persNotMode` | number |  |
| `responseMode` | number |  |
| `responseTime` | number |  |
| `signalingMode` | number |  |
| `tierResponseTime` | number |  |

## Native endpoint

Through the native SIGNL4 API, this operation is `GET /v2/teams/{teamId}/alertSettings` (base URL `https://connect.signl4.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-team-alert-settings.md) for the provider-specific parameters and requirements.

