# Minimax: Get Voice

Retrieves available voices from Minimax.

```
POST https://connect.mindcloud.co/v2/universal/apps/minimax/actions/get-voice/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Minimax `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/minimax/actions/get-voice/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/minimax/actions/get-voice/run', {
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
      "base_resp": {
        "status_code": 1,
        "status_msg": "string"
      },
      "music_generation": "string",
      "system_voice": "string",
      "voice_cloning": "string",
      "voice_generation": "string",
      "voice_slots": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `base_resp` | object |  |
| `base_resp.status_code` | number |  |
| `base_resp.status_msg` | string |  |
| `music_generation` | string |  |
| `system_voice` | string |  |
| `voice_cloning` | string |  |
| `voice_generation` | string |  |
| `voice_slots` | string |  |

## Native endpoint

Through the native Minimax API, this operation is `POST /v1/get_voice` (base URL `https://api.minimax.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-voice.md) for the provider-specific parameters and requirements.

