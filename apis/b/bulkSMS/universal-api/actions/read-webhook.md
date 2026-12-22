# BulkSMS: Read Webhook

Retrieves a webhook from BulkSMS by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/bulkSMS/actions/read-webhook/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BulkSMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bulkSMS/actions/read-webhook/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bulkSMS/actions/read-webhook/run', {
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
| `id` | string | yes | The webhook ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "contactEmailAddress": "ava@example.com",
      "id": 1,
      "name": "Ava Chen",
      "onWebApp": true,
      "triggerScope": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `contactEmailAddress` | string |  |
| `id` | number |  |
| `name` | string |  |
| `onWebApp` | boolean |  |
| `triggerScope` | string |  |
| `url` | string |  |

## Native endpoint

Through the native BulkSMS API, this operation is `GET /webhooks/:id` (base URL `https://api.bulksms.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/read-webhook.md) for the provider-specific parameters and requirements.

