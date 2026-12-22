# VoiceShot: Query Call By Call ID

Retrieves a call from VoiceShot by call ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/voiceShot/actions/query-call-by-call-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a VoiceShot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voiceShot/actions/query-call-by-call-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "menuId": "string",
    "callId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/voiceShot/actions/query-call-by-call-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "menuId": "string",
      "callId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `menuId` | string | yes | VoiceShot campaign identifier. |
| `callId` | string | yes | Call identifier to query. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "comment": "string",
      "errorId": "string",
      "menuId": "string",
      "phoneNumbers": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `comment` | string | VoiceShot response comment or error message. |
| `errorId` | string | VoiceShot response error code. 0 means ok. |
| `menuId` | string | VoiceShot campaign identifier returned by the query. |
| `phoneNumbers` | array<object> | Phone-number results returned by VoiceShot. |

## Native endpoint

Through the native VoiceShot API, this operation is `POST /ivrapi.asp` (base URL `https://api.voiceshot.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/query-call-by-call-id.md) for the provider-specific parameters and requirements.

