# UbiBot: List Channel Keys

Retrieves channel API keys from UbiBot.

```
POST https://connect.mindcloud.co/v2/universal/apps/ubiBot/actions/list-channel-keys/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UbiBot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ubiBot/actions/list-channel-keys/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ubiBot/actions/list-channel-keys/run', {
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
| `channelId` | string | no | UbiBot channel identifier from the channel URL or channel list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "read_keys": [
        {
          "created_at": "2026-05-07T12:00:00.000Z",
          "note": "string",
          "read_key": "string",
          "updated_at": "2026-05-07T12:00:00.000Z"
        }
      ],
      "result": "string",
      "server_time": "2026-05-07T12:00:00.000Z",
      "write_key": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `read_keys` | array<object> | Read-only keys available for the channel. |
| `read_keys[].created_at` | date | Key creation time. |
| `read_keys[].note` | string | Optional note for the read-only key. |
| `read_keys[].read_key` | string | Read-only API key. |
| `read_keys[].updated_at` | date | Key update time. |
| `result` | string | UbiBot success or error result status. |
| `server_time` | date | UbiBot server timestamp. |
| `write_key` | string | Current channel write key. |

## Native endpoint

Through the native UbiBot API, this operation is `GET /channels/:channelId/api_keys` (base URL `https://webapi.ubibot.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-channel-keys.md) for the provider-specific parameters and requirements.

