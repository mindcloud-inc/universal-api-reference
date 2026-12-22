# Devin: Send Session Message

Creates a session message in Devin.

```
POST https://connect.mindcloud.co/v2/universal/apps/devin/actions/send-session-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Devin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/devin/actions/send-session-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "devinId": "string",
    "message": "string",
    "orgId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/devin/actions/send-session-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "devinId": "string",
      "message": "string",
      "orgId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `devinId` | string | yes | Session ID prefixed with devin-. |
| `message` | string | yes | Message to send to the active Devin session. |
| `orgId` | string | yes | Devin organization ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message_id": "string",
      "session_id": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message_id` | string | Created message ID when returned. |
| `session_id` | string | Devin session ID. |
| `status` | string | Send status. |

## Native endpoint

Through the native Devin API, this operation is `POST /v3/organizations/:org_id/sessions/:devin_id/messages` (base URL `https://api.devin.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-session-message.md) for the provider-specific parameters and requirements.

