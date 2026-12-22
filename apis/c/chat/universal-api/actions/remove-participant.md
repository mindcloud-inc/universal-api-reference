# 2Chat: Remove Participant

Updates a WhatsApp group in 2Chat by removing participants.

```
POST https://connect.mindcloud.co/v2/universal/apps/chat/actions/remove-participant/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 2Chat `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chat/actions/remove-participant/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "group_uuid": "string",
    "fromNumber": "string",
    "participants[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chat/actions/remove-participant/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "group_uuid": "string",
      "fromNumber": "string",
      "participants[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `group_uuid` | string | yes | The UUID of the WhatsApp group. |
| `fromNumber` | string | yes | The WhatsApp number connected to 2Chat that removes participants. |
| `participants[]` | array<string> | yes | The phone numbers to remove from the group. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native 2Chat API returns.

## Native endpoint

Through the native 2Chat API, this operation is `POST /whatsapp/group/:group_uuid/remove-participant` (base URL `https://api.p.2chat.io/open`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-participant.md) for the provider-specific parameters and requirements.

