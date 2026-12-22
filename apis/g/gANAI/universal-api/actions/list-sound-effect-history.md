# GAN.AI: List Sound Effect History

Retrieves sound effect generation history from GAN.AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/gANAI/actions/list-sound-effect-history/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GAN.AI `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gANAI/actions/list-sound-effect-history/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gANAI/actions/list-sound-effect-history/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "createdAt": "2026-05-07T12:00:00.000Z",
      "generationParams": {
        "creativity": 1,
        "durationSeconds": 1,
        "seed": "string"
      },
      "inferenceId": "string",
      "sfxPrompt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `generationParams.creativity` | number |  |
| `generationParams.durationSeconds` | number |  |
| `generationParams.seed` | string |  |
| `inferenceId` | string |  |
| `sfxPrompt` | string |  |

## Native endpoint

Through the native GAN.AI API, this operation is `GET /v1/sfx/history` (base URL `https://os.gan.ai`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-sound-effect-history.md) for the provider-specific parameters and requirements.

