# TeleSign: Get Recordings List For A Call



```
POST https://connect.mindcloud.co/v2/universal/apps/teleSign/actions/get-recordings-list-for-a-call/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TeleSign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teleSign/actions/get-recordings-list-for-a-call/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/teleSign/actions/get-recordings-list-for-a-call/run', {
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
      "date": "string",
      "file_name": "Ava Chen",
      "reference_id": "string",
      "status": "string",
      "transcribe": {
        "language_code": "string",
        "transcription": [
          {}
        ]
      },
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `date` | string |  |
| `file_name` | string |  |
| `reference_id` | string |  |
| `status` | string |  |
| `transcribe.language_code` | string |  |
| `transcribe.transcription` | array<object> |  |
| `url` | string |  |

## Native endpoint

Through the native TeleSign API, this operation is `GET /v2/call_recording/{reference_id}` (base URL `https://rest-ww.telesign.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-recordings-list-for-a-call.md) for the provider-specific parameters and requirements.

