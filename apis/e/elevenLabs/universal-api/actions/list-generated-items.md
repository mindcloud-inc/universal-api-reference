# ElevenLabs: List Generated Items

Retrieves previously generated audio from ElevenLabs.

```
POST https://connect.mindcloud.co/v2/universal/apps/elevenLabs/actions/list-generated-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ElevenLabs `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/elevenLabs/actions/list-generated-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/elevenLabs/actions/list-generated-items/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pageSize` | number | no |  |
| `startAfterHistoryItemId` | string | no |  |
| `voiceId` | string | no |  |
| `modelId` | string | no |  |
| `dateBeforeUnix` | number | no |  |
| `dateAfterUnix` | number | no |  |
| `sortDirection` | string | no |  |
| `search` | string | no |  |
| `source` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native ElevenLabs API returns.

## Native endpoint

Through the native ElevenLabs API, this operation is `GET /history` (base URL `https://api.elevenlabs.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-generated-items.md) for the provider-specific parameters and requirements.

