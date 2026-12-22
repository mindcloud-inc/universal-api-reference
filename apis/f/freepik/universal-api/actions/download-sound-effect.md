# Freepik: Download Sound Effect



```
POST https://connect.mindcloud.co/v2/universal/apps/freepik/actions/download-sound-effect/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Freepik `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freepik/actions/download-sound-effect/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/freepik/actions/download-sound-effect/run', {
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
| `sfxId` | number | yes | Freepik sound effect identifier to download. Default: `582`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "download_url": "https://example.com",
      "id": 1,
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `download_url` | string | Sound effect download URL. |
| `id` | number | Sound effect ID. |
| `title` | string | Sound effect title. |

## Native endpoint

Through the native Freepik API, this operation is `GET /v1/sound-effects/{{sfx-id}}/download` (base URL `https://api.freepik.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/download-sound-effect.md) for the provider-specific parameters and requirements.

