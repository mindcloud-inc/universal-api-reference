# UbiBot: Get Channel

Retrieves a channel and its latest sensor data from UbiBot.

```
POST https://connect.mindcloud.co/v2/universal/apps/ubiBot/actions/get-channel/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UbiBot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ubiBot/actions/get-channel/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "channelId": "12345"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ubiBot/actions/get-channel/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "channelId": "12345"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `channelId` | string | yes | UbiBot channel identifier from the channel URL or channel list. Example: `12345`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "channels": [
        {
          "channel_id": "string",
          "field1": "string",
          "field2": "string",
          "field3": "string",
          "last_entry_date": "2026-05-07T12:00:00.000Z",
          "last_values": "string",
          "name": "Ava Chen",
          "net": "string",
          "public_flag": "string",
          "usage": "string"
        }
      ],
      "result": "string",
      "server_time": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `channels` | array<object> | Metadata for the requested channel. |
| `channels[].channel_id` | string | Channel identifier. |
| `channels[].field1` | string | Sensor field name. |
| `channels[].field2` | string | Sensor field name. |
| `channels[].field3` | string | Sensor field name. |
| `channels[].last_entry_date` | date | Last sync time. |
| `channels[].last_values` | string | Last sensor values encoded by UbiBot. |
| `channels[].name` | string | Channel name. |
| `channels[].net` | string | Connection state code. |
| `channels[].public_flag` | string | Device public permission flag. |
| `channels[].usage` | string | Device used storage. |
| `result` | string | UbiBot success or error result status. |
| `server_time` | date | UbiBot server timestamp. |

## Native endpoint

Through the native UbiBot API, this operation is `GET /channels/:channelId` (base URL `https://webapi.ubibot.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-channel.md) for the provider-specific parameters and requirements.

