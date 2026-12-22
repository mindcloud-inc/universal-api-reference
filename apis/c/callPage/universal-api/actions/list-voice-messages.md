# CallPage: List Voice Messages

Retrieves all voice messages from CallPage.

```
POST https://connect.mindcloud.co/v2/universal/apps/callPage/actions/list-voice-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CallPage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/callPage/actions/list-voice-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "widgetId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/callPage/actions/list-voice-messages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "widgetId": 1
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "disabled": true,
      "enabled": true,
      "message_id": "string",
      "recording": {
        "full_url": "https://example.com"
      },
      "updated_at": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `disabled` | boolean | Whether the message is disabled. |
| `enabled` | boolean | Whether the voice message is enabled. |
| `message_id` | string | The voice message identifier. |
| `recording.full_url` | string | The full recording URL. |
| `updated_at` | string | When the custom voice message was updated. |

## Native endpoint

Through the native CallPage API, this operation is `GET /voice/all` (base URL `https://core.callpage.io/api/v1/external`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-voice-messages.md) for the provider-specific parameters and requirements.

