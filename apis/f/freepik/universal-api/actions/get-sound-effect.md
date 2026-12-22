# Freepik: Get Sound Effect



```
POST https://connect.mindcloud.co/v2/universal/apps/freepik/actions/get-sound-effect/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Freepik `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freepik/actions/get-sound-effect/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sfxId": "582"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/freepik/actions/get-sound-effect/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sfxId": "582"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sfxId` | number | yes | Freepik sound effect identifier. Default: `582`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": {},
      "created_at": "2026-05-07T12:00:00.000Z",
      "download_count": 1,
      "duration": 1,
      "file_url": "https://example.com",
      "id": 1,
      "is_premium": true,
      "popularity": 1,
      "tags": [
        {}
      ],
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | object | Category details. |
| `created_at` | date | Creation timestamp. |
| `download_count` | number | Download count. |
| `duration` | number | Duration in seconds. |
| `file_url` | string | Audio file URL. |
| `id` | number | Sound effect ID. |
| `is_premium` | boolean | Whether the sound effect is premium. |
| `popularity` | number | Popularity score. |
| `tags` | array<object> | Tags. |
| `title` | string | Sound effect title. |

## Native endpoint

Through the native Freepik API, this operation is `GET /v1/sound-effects/{{sfx-id}}` (base URL `https://api.freepik.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sound-effect.md) for the provider-specific parameters and requirements.

