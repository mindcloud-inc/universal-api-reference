# Voicemaker: List VoxFX Effects

Retrieves available VoxFX effects from Voicemaker.

```
POST https://connect.mindcloud.co/v2/universal/apps/voicemaker/actions/list-vox-fx-effects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Voicemaker `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voicemaker/actions/list-vox-fx-effects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/voicemaker/actions/list-vox-fx-effects/run', {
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
      "data": [
        {}
      ],
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> |  |
| `success` | boolean |  |

## Native endpoint

Through the native Voicemaker API, this operation is `GET effects/voxfx` (base URL `https://developer.voicemaker.in`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-vox-fx-effects.md) for the provider-specific parameters and requirements.

