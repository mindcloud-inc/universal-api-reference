# LogMeIn: Acknowledge Alerts

Updates alerts by acknowledging them in LogMeIn.

```
POST https://connect.mindcloud.co/v2/universal/apps/logMeIn/actions/acknowledge-alerts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LogMeIn `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/logMeIn/actions/acknowledge-alerts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "acknowledgeData[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/logMeIn/actions/acknowledge-alerts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "acknowledgeData[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `acknowledgeData[]` | array<object> | yes | Array of alert/device pairs to acknowledge. GoTo documents a maximum of 100 items. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "acknowledged": true,
      "alertId": "string",
      "deviceId": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `acknowledged` | boolean |  |
| `alertId` | string |  |
| `deviceId` | string |  |
| `status` | string |  |

## Native endpoint

Through the native LogMeIn API, this operation is `POST /goto-resolve-alerts/v1/acknowledge` (base URL `https://api.goto.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/acknowledge-alerts.md) for the provider-specific parameters and requirements.

