# Voicemaker: List Voice Clones

Retrieves all voice clones from Voicemaker.

```
POST https://connect.mindcloud.co/v2/universal/apps/voicemaker/actions/list-voice-clones/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Voicemaker `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voicemaker/actions/list-voice-clones/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/voicemaker/actions/list-voice-clones/run', {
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
| `page` | number | no | Page number to return. |
| `limit` | number | no | Maximum number of voice clones to return. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "clonesLimit": 1,
      "count": 1,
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
| `clonesLimit` | number |  |
| `count` | number |  |
| `data` | array<object> |  |
| `success` | boolean |  |

## Native endpoint

Through the native Voicemaker API, this operation is `GET api/v1/voice-clones` (base URL `https://developer.voicemaker.in`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-voice-clones.md) for the provider-specific parameters and requirements.

