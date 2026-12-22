# Flespi: List channel messages



```
POST https://connect.mindcloud.co/v2/universal/apps/flespi/actions/list-channel-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Flespi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flespi/actions/list-channel-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flespi/actions/list-channel-messages/run', {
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
      "channel_id": 1,
      "ident": "string",
      "result": [
        {}
      ],
      "timestamp": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `channel_id` | number | Channel ID. |
| `ident` | string | Device ident. |
| `result` | array<object> | Flespi response result items. |
| `timestamp` | date | Message timestamp. |

## Native endpoint

Through the native Flespi API, this operation is `GET /gw/channels/all/messages` (base URL `https://flespi.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-channel-messages.md) for the provider-specific parameters and requirements.

