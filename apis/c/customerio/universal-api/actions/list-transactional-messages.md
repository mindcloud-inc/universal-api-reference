# Customer.io: List Transactional Messages

Retrieves transactional messages from Customer.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/customerio/actions/list-transactional-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Customer.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/customerio/actions/list-transactional-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/customerio/actions/list-transactional-messages/run', {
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
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "hideMessageBody": true,
      "id": 1,
      "linkTracking": true,
      "name": "Ava Chen",
      "openTracking": true,
      "queueDrafts": true,
      "sendToUnsubscribed": true,
      "triggerName": "Ava Chen",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date | When the transactional message was created. |
| `description` | string | The transactional message description. |
| `hideMessageBody` | boolean | Whether message contents are retained in delivery history. |
| `id` | number | The identifier Customer.io assigned to the transactional message. |
| `linkTracking` | boolean | Whether link tracking is enabled. |
| `name` | string | The transactional message name. |
| `openTracking` | boolean | Whether open tracking is enabled. |
| `queueDrafts` | boolean | Whether deliveries queue as drafts instead of sending automatically. |
| `sendToUnsubscribed` | boolean | Whether unsubscribed people can still trigger the message. |
| `triggerName` | string | The trigger name configured for the transactional message. |
| `updatedAt` | date | When the transactional message was last updated. |

## Native endpoint

Through the native Customer.io API, this operation is `GET /v1/transactional` (base URL `https://api.customer.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-transactional-messages.md) for the provider-specific parameters and requirements.

