# Shuffll: List Tone of Voice Options

Retrieves tone of voice options from Shuffll.

```
POST https://connect.mindcloud.co/v2/universal/apps/shuffll/actions/list-tone-of-voice-options/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shuffll `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shuffll/actions/list-tone-of-voice-options/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shuffll/actions/list-tone-of-voice-options/run', {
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
      "tones": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `tones` | array<object> | Available tone of voice options. |

## Native endpoint

Through the native Shuffll API, this operation is `GET /auth/config/tone_of_voice` (base URL `https://api.shuffll.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-tone-of-voice-options.md) for the provider-specific parameters and requirements.

