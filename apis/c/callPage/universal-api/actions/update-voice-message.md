# CallPage: Update Voice Message

Updates an existing voice message in CallPage.

```
POST https://connect.mindcloud.co/v2/universal/apps/callPage/actions/update-voice-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CallPage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/callPage/actions/update-voice-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "widgetId": 1,
    "messageId": "client.end_failed",
    "enabled": true
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/callPage/actions/update-voice-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "widgetId": 1,
      "messageId": "client.end_failed",
      "enabled": true
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `widgetId` | number | yes | The widget identifier. |
| `messageId` | list<string> | yes | The voice message identifier. One of: `client.end_failed`, `client.end_success`, `client.start`, `manager.start`, `manager.start_manual`. |
| `enabled` | boolean | yes | Whether the voice message should be enabled. |
| `file` | string | no | A public URL to an audio file. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number | The updated custom voice message identifier. |

## Native endpoint

Through the native CallPage API, this operation is `POST /voice/update` (base URL `https://core.callpage.io/api/v1/external`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-voice-message.md) for the provider-specific parameters and requirements.

