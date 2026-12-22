# CAMB.AI: List Voices

Retrieves all available voices from CAMB.AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/cAMBAI/actions/list-voices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CAMB.AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cAMBAI/actions/list-voices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cAMBAI/actions/list-voices/run', {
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
      "age": 1,
      "description": "string",
      "gender": 1,
      "id": 1,
      "import_counter": 1,
      "is_published": true,
      "language": 1,
      "owner": {},
      "owner_id": 1,
      "tags": [
        "string"
      ],
      "task_count": 1,
      "transcript": "string",
      "voice_name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `age` | number | Approximate age metadata for the voice. |
| `description` | string | Description of the voice. |
| `gender` | number | Gender code for the voice. |
| `id` | number | Unique identifier for the voice. |
| `import_counter` | number | Internal import counter returned by CAMB.AI. |
| `is_published` | boolean | Whether the voice is published to the marketplace. |
| `language` | number | Language identifier associated with the voice. |
| `owner` | object | Owner details returned by CAMB.AI. |
| `owner_id` | number | Owner identifier for the voice. |
| `tags` | array<string> | Tags associated with the voice. |
| `task_count` | number | Internal task count returned by CAMB.AI. |
| `transcript` | string | Transcript used for the voice sample when available. |
| `voice_name` | string | Display name of the voice. |

## Native endpoint

Through the native CAMB.AI API, this operation is `GET /list-voices` (base URL `https://client.camb.ai/apis`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-voices.md) for the provider-specific parameters and requirements.

