# Pumble: List Scheduled Messages

Retrieves scheduled messages from Pumble.

```
POST https://connect.mindcloud.co/v2/universal/apps/pumble/actions/list-scheduled-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pumble `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pumble/actions/list-scheduled-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pumble/actions/list-scheduled-messages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `channelId` | string | no |  |
| `cursor` | string | no |  |
| `limit` | number | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "hasMore": true,
      "scheduledMessages": {
        "author": "string",
        "channelId": "string",
        "id": "string",
        "sendAt": 1,
        "text": "string",
        "workspaceId": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `hasMore` | boolean |  |
| `scheduledMessages.author` | string |  |
| `scheduledMessages.channelId` | string |  |
| `scheduledMessages.id` | string |  |
| `scheduledMessages.sendAt` | number |  |
| `scheduledMessages.text` | string |  |
| `scheduledMessages.workspaceId` | string |  |

## Native endpoint

Through the native Pumble API, this operation is `GET /fetchScheduledMessages` (base URL `https://pumble-api-keys.addons.marketplace.cake.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-scheduled-messages.md) for the provider-specific parameters and requirements.

