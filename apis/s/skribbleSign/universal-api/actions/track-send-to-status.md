# Skribble Sign: Track Send-To Status

Retrieves Send-To delivery status from Skribble Sign.

```
POST https://connect.mindcloud.co/v2/universal/apps/skribbleSign/actions/track-send-to-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Skribble Sign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/skribbleSign/actions/track-send-to-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sendToId": "string",
    "accessCode": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/skribbleSign/actions/track-send-to-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sendToId": "string",
      "accessCode": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sendToId` | string | yes | The Send-To object ID. |
| `accessCode` | string | yes | The Send-To access code. This will be sent as the X-Accesscode header. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "creator": {},
      "signers": [
        {}
      ],
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `creator` | object | Creator details. |
| `signers` | array<object> | Signer details. |
| `status` | string | Send-To status. |

## Native endpoint

Through the native Skribble Sign API, this operation is `GET /v2/sendto/:sendToId/track` (base URL `https://api.skribble.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/track-send-to-status.md) for the provider-specific parameters and requirements.

