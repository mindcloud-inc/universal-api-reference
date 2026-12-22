# eSign Genie: Get Webhook Channel Details

Retrieves webhook channel details from eSign Genie.

```
POST https://connect.mindcloud.co/v2/universal/apps/eSignGenie/actions/get-webhook-channel-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eSign Genie `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eSignGenie/actions/get-webhook-channel-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "channelId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eSignGenie/actions/get-webhook-channel-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "channelId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `channelId` | number | yes | The Foxit eSign webhook channel ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "channel": {
        "channelId": 1,
        "channelName": "Ava Chen",
        "eventsSubscribedMap": {
          "folderSent": true
        },
        "status": "string",
        "webhookLevel": "string",
        "webhookUrl": "https://example.com"
      },
      "result": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `channel.channelId` | number |  |
| `channel.channelName` | string |  |
| `channel.eventsSubscribedMap.folderSent` | boolean |  |
| `channel.status` | string |  |
| `channel.webhookLevel` | string |  |
| `channel.webhookUrl` | string |  |
| `result` | string |  |

## Native endpoint

Through the native eSign Genie API, this operation is `GET /webhook/mychannel` (base URL `https://na1.foxitesign.foxit.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-webhook-channel-details.md) for the provider-specific parameters and requirements.

