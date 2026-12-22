# BulkSMS: Show Message

Retrieves a message from BulkSMS by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/bulkSMS/actions/show-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BulkSMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bulkSMS/actions/show-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bulkSMS/actions/show-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The BulkSMS message ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "body": "string",
      "creditCost": 1,
      "encoding": "string",
      "from": "string",
      "id": "string",
      "numberOfParts": 1,
      "relatedSentMessageId": "string",
      "status": {},
      "submission": {},
      "to": "string",
      "type": "string",
      "userSuppliedId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `body` | string |  |
| `creditCost` | number |  |
| `encoding` | string |  |
| `from` | string |  |
| `id` | string |  |
| `numberOfParts` | number |  |
| `relatedSentMessageId` | string |  |
| `status` | object |  |
| `submission` | object |  |
| `to` | string |  |
| `type` | string |  |
| `userSuppliedId` | string |  |

## Native endpoint

Through the native BulkSMS API, this operation is `GET /messages/:id` (base URL `https://api.bulksms.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/show-message.md) for the provider-specific parameters and requirements.

