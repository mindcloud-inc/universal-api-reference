# Pumble: Get Scheduled Message

Retrieves a scheduled message from Pumble by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/pumble/actions/get-scheduled-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pumble `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pumble/actions/get-scheduled-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "scheduledMessageId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pumble/actions/get-scheduled-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "scheduledMessageId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `scheduledMessageId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "author": "string",
      "channelId": "string",
      "id": "string",
      "sendAt": 1,
      "text": "string",
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `author` | string |  |
| `channelId` | string |  |
| `id` | string |  |
| `sendAt` | number |  |
| `text` | string |  |
| `workspaceId` | string |  |

## Native endpoint

Through the native Pumble API, this operation is `GET /fetchScheduledMessage` (base URL `https://pumble-api-keys.addons.marketplace.cake.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-scheduled-message.md) for the provider-specific parameters and requirements.

