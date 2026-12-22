# CallTrackingMetrics: Update Call Setting

Updates an existing call setting in CallTrackingMetrics.

```
POST https://connect.mindcloud.co/v2/universal/apps/callTrackingMetrics/actions/update-call-setting/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CallTrackingMetrics `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/callTrackingMetrics/actions/update-call-setting/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "callSettingId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/callTrackingMetrics/actions/update-call-setting/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "callSettingId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `callSettingId` | string | yes | The CallTrackingMetrics call setting ID. |
| `description` | string | no | An updated description for the call setting. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountId": 1,
      "calleridEnabled": true,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "default": true,
      "description": "string",
      "id": "string",
      "inboundRecordingsOn": true,
      "name": "Ava Chen",
      "outboundRecordingOn": true,
      "playMessage": "string",
      "spamBlocking": true,
      "transcription": true,
      "updateAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | number |  |
| `calleridEnabled` | boolean |  |
| `createdAt` | date |  |
| `default` | boolean |  |
| `description` | string |  |
| `id` | string |  |
| `inboundRecordingsOn` | boolean |  |
| `name` | string |  |
| `outboundRecordingOn` | boolean |  |
| `playMessage` | string |  |
| `spamBlocking` | boolean |  |
| `transcription` | boolean |  |
| `updateAt` | date |  |

## Native endpoint

Through the native CallTrackingMetrics API, this operation is `PUT /accounts/:accountId/call_settings/:callSettingId.json` (base URL `https://api.calltrackingmetrics.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-call-setting.md) for the provider-specific parameters and requirements.

