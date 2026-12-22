# eSign Genie: Update Webhook Channel

Updates an existing webhook channel in eSign Genie.

```
POST https://connect.mindcloud.co/v2/universal/apps/eSignGenie/actions/update-webhook-channel/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eSign Genie `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eSignGenie/actions/update-webhook-channel/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eSignGenie/actions/update-webhook-channel/run', {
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
      "channel": {
        "channelId": 1,
        "channelName": "Ava Chen",
        "status": "string",
        "webhookUrl": "https://example.com"
      },
      "message": "string",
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
| `channel.status` | string |  |
| `channel.webhookUrl` | string |  |
| `message` | string |  |
| `result` | string |  |

## Native endpoint

Through the native eSign Genie API, this operation is `POST /webhook/updatewebhookchannel` (base URL `https://na1.foxitesign.foxit.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-webhook-channel.md) for the provider-specific parameters and requirements.

