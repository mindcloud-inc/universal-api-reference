# Callbell: Get Message Status

Retrieves message status details from Callbell.

```
POST https://connect.mindcloud.co/v2/universal/apps/callbell/actions/get-message-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Callbell `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/callbell/actions/get-message-status/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/callbell/actions/get-message-status/run', {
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
| `uuid` | string | yes | Identifier of the message sent through the API. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contact": {},
      "conversation": {},
      "messageStatusPayload": {},
      "status": "string",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contact` | object |  |
| `conversation` | object |  |
| `messageStatusPayload` | object |  |
| `status` | string |  |
| `uuid` | string |  |

## Native endpoint

Through the native Callbell API, this operation is `GET /messages/status/:uuid` (base URL `https://api.callbell.eu/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-message-status.md) for the provider-specific parameters and requirements.

