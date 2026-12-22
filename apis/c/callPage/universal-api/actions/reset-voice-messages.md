# CallPage: Reset Voice Messages

Deletes all voice messages from CallPage.

```
POST https://connect.mindcloud.co/v2/universal/apps/callPage/actions/reset-voice-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CallPage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/callPage/actions/reset-voice-messages/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/callPage/actions/reset-voice-messages/run', {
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
| `messageId` | list<string> | no | The voice message identifier. One of: `client.end_failed`, `client.end_success`, `client.start`, `manager.start`, `manager.start_manual`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native CallPage API returns.

## Native endpoint

Through the native CallPage API, this operation is `POST /voice/reset` (base URL `https://core.callpage.io/api/v1/external`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/reset-voice-messages.md) for the provider-specific parameters and requirements.

