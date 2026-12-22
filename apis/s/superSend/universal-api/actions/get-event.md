# SuperSend: Get Event

Retrieves an event from SuperSend.

```
POST https://connect.mindcloud.co/v2/universal/apps/superSend/actions/get-event/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SuperSend `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/superSend/actions/get-event/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/superSend/actions/get-event/run', {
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
| `id` | string | yes | Resource ID (UUID) |

## Response

```json
{
  "success": true,
  "data": [
    {
      "autoresponse": true,
      "bounced": true,
      "campaign_id": "string",
      "campaign": {
        "id": "string",
        "name": "Ava Chen"
      },
      "channel": "string",
      "clicked": true,
      "clicks": 1,
      "contact_id": "string",
      "contact": {
        "email": "ava@example.com",
        "first_name": "Ava",
        "id": "string",
        "last_name": "Chen"
      },
      "created_at": "2026-05-07T12:00:00.000Z",
      "date": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "opened": true,
      "opens": 1,
      "replied": true,
      "replies": 1,
      "sender_id": "string",
      "sender": {
        "email": "ava@example.com",
        "id": "string",
        "send_as": "string"
      },
      "sequence_step": 1,
      "subject": "string",
      "type": "string",
      "unsubscribes": 1,
      "updated_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `autoresponse` | boolean |  |
| `bounced` | boolean |  |
| `campaign_id` | string |  |
| `campaign.id` | string |  |
| `campaign.name` | string |  |
| `channel` | string |  |
| `clicked` | boolean |  |
| `clicks` | number |  |
| `contact_id` | string |  |
| `contact.email` | string |  |
| `contact.first_name` | string |  |
| `contact.id` | string |  |
| `contact.last_name` | string |  |
| `created_at` | date |  |
| `date` | date |  |
| `id` | string |  |
| `opened` | boolean |  |
| `opens` | number |  |
| `replied` | boolean |  |
| `replies` | number |  |
| `sender_id` | string |  |
| `sender.email` | string |  |
| `sender.id` | string |  |
| `sender.send_as` | string |  |
| `sequence_step` | number |  |
| `subject` | string |  |
| `type` | string |  |
| `unsubscribes` | number |  |
| `updated_at` | date |  |

## Native endpoint

Through the native SuperSend API, this operation is `GET /events/{id}` (base URL `https://api.supersend.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-event.md) for the provider-specific parameters and requirements.

