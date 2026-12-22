# Vadootv: Get voices

Retrieves available AI voices from Vadootv.

```
POST https://connect.mindcloud.co/v2/universal/apps/vadootv/actions/get-voices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vadootv `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vadootv/actions/get-voices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vadootv/actions/get-voices/run', {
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
      "": [
        {
          "accent": "string",
          "gender": "string",
          "name": "Ava Chen",
          "preview_url": "https://example.com",
          "voice_id": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `[]` | array<object> | Available voice records. |
| `[].accent` | string | Voice accent. |
| `[].gender` | string | Voice gender. |
| `[].name` | string | Voice display name. |
| `[].preview_url` | string | Preview audio URL for the voice. |
| `[].voice_id` | string | Provider voice identifier. |

## Native endpoint

Through the native Vadootv API, this operation is `GET /api/get_voices` (base URL `https://aiapi.vadoo.tv`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-voices.md) for the provider-specific parameters and requirements.

