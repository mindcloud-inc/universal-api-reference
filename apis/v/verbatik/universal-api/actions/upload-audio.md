# Verbatik: Upload Audio

Uploads audio for Verbatik voice cloning.

```
POST https://connect.mindcloud.co/v2/universal/apps/verbatik/actions/upload-audio/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Verbatik `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/verbatik/actions/upload-audio/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/verbatik/actions/upload-audio/run', {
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
      "audio_url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `audio_url` | string |  |

## Native endpoint

Through the native Verbatik API, this operation is `POST /audio-upload` (base URL `https://api.verbatik.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/upload-audio.md) for the provider-specific parameters and requirements.

