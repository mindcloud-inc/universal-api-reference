# Uchat: Send Plugin Message

Sends an array-wrapped message payload to a Uchat plugin.

```
POST https://connect.mindcloud.co/v2/universal/apps/uchat/actions/send-plugin-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Uchat `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uchat/actions/send-plugin-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "payload[]": "123456789123",
    "pluginId": "youtube"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uchat/actions/send-plugin-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "payload[]": "123456789123",
      "pluginId": "youtube"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `payload[]` | array | yes | Array-wrapped JSON payload passed to the target Uchat plugin. Example: `123456789123`. |
| `pluginId` | string | yes | Installed Uchat plugin identifier from the /plugin/{pluginId} path. Example: `youtube`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Uchat API returns.

## Native endpoint

Through the native Uchat API, this operation is `POST /plugin/:pluginId` (base URL `https://api.uchat.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-plugin-message.md) for the provider-specific parameters and requirements.

