# elmah.io: Fix Message

Marks a message as fixed in elmah.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/elmahio/actions/fix-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a elmah.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/elmahio/actions/fix-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "logId": "string",
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/elmahio/actions/fix-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "logId": "string",
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `logId` | string | yes | The ID of the log containing the message. |
| `id` | string | yes | The ID of the message to fix. |
| `markAllAsFixed` | boolean | no | If true, all instances of the log message are set to fixed. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native elmah.io API returns.

## Native endpoint

Through the native elmah.io API, this operation is `POST /v3/messages/:logId/:id/_fix` (base URL `https://api.elmah.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fix-message.md) for the provider-specific parameters and requirements.

