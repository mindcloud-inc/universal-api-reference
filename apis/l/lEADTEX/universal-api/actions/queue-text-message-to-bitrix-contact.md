# LEADTEX: Queue Text Message To Bitrix Contact

Queues a text message to a Bitrix contact in LEADTEX.

```
POST https://connect.mindcloud.co/v2/universal/apps/lEADTEX/actions/queue-text-message-to-bitrix-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LEADTEX `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lEADTEX/actions/queue-text-message-to-bitrix-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bitrix_contact_id": 1,
    "text": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lEADTEX/actions/queue-text-message-to-bitrix-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bitrix_contact_id": 1,
      "text": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bitrix_contact_id` | number | yes | Bitrix contact ID. |
| `text` | string | yes | Text message to queue. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bitrix_contact_id": 1,
      "errors": {},
      "message_id": "string",
      "success": true,
      "text": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bitrix_contact_id` | number |  |
| `errors` | object |  |
| `message_id` | string |  |
| `success` | boolean |  |
| `text` | string |  |

## Native endpoint

Through the native LEADTEX API, this operation is `POST /sendMessageToQueue?api_token={{credentials.apiKey}}` (base URL `https://app.leadteh.ru/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/queue-text-message-to-bitrix-contact.md) for the provider-specific parameters and requirements.

