# Das Keyboard 5Q: Delete Signal By Zone

Deletes a signal by zone ID from Das Keyboard 5Q.

```
POST https://connect.mindcloud.co/v2/universal/apps/dasKeyboard5Q/actions/delete-signal-by-zone/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Das Keyboard 5Q `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dasKeyboard5Q/actions/delete-signal-by-zone/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pid": "DK5QPID",
    "zoneId": "KEY_Q"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dasKeyboard5Q/actions/delete-signal-by-zone/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pid": "DK5QPID",
      "zoneId": "KEY_Q"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pid` | string | yes | PID of the device whose zone signal should be deleted. Example: `DK5QPID`. |
| `zoneId` | string | yes | Keyboard zone whose signal should be deleted. Example: `KEY_Q`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Das Keyboard 5Q API returns.

## Native endpoint

Through the native Das Keyboard 5Q API, this operation is `DELETE /signals/pid/:pid/zoneId/:zoneId` (base URL `https://q2.daskeyboard.com/api/1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-signal-by-zone.md) for the provider-specific parameters and requirements.

