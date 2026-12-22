# Avoma: Get Recording By UUID

Retrieves a recording by UUID from Avoma.

```
POST https://connect.mindcloud.co/v2/universal/apps/avoma/actions/get-recording-by-uuid/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Avoma `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/avoma/actions/get-recording-by-uuid/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/avoma/actions/get-recording-by-uuid/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uuid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uuid` | string | yes | Unique ID of the recording. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "audio_url": "https://example.com",
      "meeting_uuid": "string",
      "uuid": "string",
      "valid_till": "2026-05-07T12:00:00.000Z",
      "video_url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `audio_url` | string |  |
| `meeting_uuid` | string |  |
| `uuid` | string |  |
| `valid_till` | date |  |
| `video_url` | string |  |

## Native endpoint

Through the native Avoma API, this operation is `GET /v1/recordings/:uuid/` (base URL `https://api.avoma.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-recording-by-uuid.md) for the provider-specific parameters and requirements.

