# Customers.ai: Send Dialogue

Sends a dialogue to a contact in Customers.ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/customersai/actions/send-dialogue/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Customers.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/customersai/actions/send-dialogue/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "recipientId": "string",
    "dialogueId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/customersai/actions/send-dialogue/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "recipientId": "string",
      "dialogueId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `recipientId` | string | yes | Recipient ID or contact ID of the contact to message. |
| `dialogueId` | number | yes | Dialogue ID to send to the contact. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Customers.ai API returns.

## Native endpoint

Through the native Customers.ai API, this operation is `POST /contacts/:recipient_id/send_dialogue` (base URL `https://api.mobilemonkey.com/public`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-dialogue.md) for the provider-specific parameters and requirements.

