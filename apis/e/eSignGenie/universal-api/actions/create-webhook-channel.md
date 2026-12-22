# eSign Genie: Create Webhook Channel

Creates a new webhook channel in eSign Genie.

```
POST https://connect.mindcloud.co/v2/universal/apps/eSignGenie/actions/create-webhook-channel/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eSign Genie `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eSignGenie/actions/create-webhook-channel/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eSignGenie/actions/create-webhook-channel/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "result": "string",
      "webhookChannel": {
        "allowAll": true,
        "channelId": 1,
        "channelName": "Ava Chen",
        "companyId": 1,
        "eventsSubscribedMap": {
          "folderCancelled": true,
          "folderDeleted": true,
          "folderExecuted": true,
          "folderSent": true,
          "folderSigned": true,
          "folderViewed": true
        },
        "status": "string",
        "webhookLevel": "string",
        "webhookSecret": "string",
        "webhookUrl": "https://example.com"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |
| `result` | string |  |
| `webhookChannel.allowAll` | boolean |  |
| `webhookChannel.channelId` | number |  |
| `webhookChannel.channelName` | string |  |
| `webhookChannel.companyId` | number |  |
| `webhookChannel.eventsSubscribedMap.folderCancelled` | boolean |  |
| `webhookChannel.eventsSubscribedMap.folderDeleted` | boolean |  |
| `webhookChannel.eventsSubscribedMap.folderExecuted` | boolean |  |
| `webhookChannel.eventsSubscribedMap.folderSent` | boolean |  |
| `webhookChannel.eventsSubscribedMap.folderSigned` | boolean |  |
| `webhookChannel.eventsSubscribedMap.folderViewed` | boolean |  |
| `webhookChannel.status` | string |  |
| `webhookChannel.webhookLevel` | string |  |
| `webhookChannel.webhookSecret` | string |  |
| `webhookChannel.webhookUrl` | string |  |

## Native endpoint

Through the native eSign Genie API, this operation is `POST /webhook/createwebhookchannel` (base URL `https://na1.foxitesign.foxit.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-webhook-channel.md) for the provider-specific parameters and requirements.

