# Zoho Backstage: Create Event Webhook



```
POST https://connect.mindcloud.co/v2/universal/apps/zohoBackstage/actions/create-event-webhook/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Backstage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoBackstage/actions/create-event-webhook/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "portalId": "string",
    "eventId": "string",
    "action[]": [
      "string"
    ],
    "name": "Ava Chen",
    "endpointUrl": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoBackstage/actions/create-event-webhook/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "portalId": "string",
      "eventId": "string",
      "action[]": ["string"],
      "name": "Ava Chen",
      "endpointUrl": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `portalId` | string | yes | The Zoho Backstage portal ID. |
| `eventId` | string | yes | The Zoho Backstage event ID. |
| `action[]` | array<string> | yes | The webhook event subscriptions. |
| `name` | string | yes | Webhook display name. |
| `endpointUrl` | string | yes | Destination URL that receives webhook deliveries. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "action": "string",
      "created_time": "2026-05-07T12:00:00.000Z",
      "endpoint_url": "https://example.com",
      "event_id": "string",
      "id": "string",
      "last_modified_time": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "portal": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `action` | string |  |
| `created_time` | date |  |
| `endpoint_url` | string |  |
| `event_id` | string |  |
| `id` | string |  |
| `last_modified_time` | date |  |
| `name` | string |  |
| `portal` | string |  |

## Native endpoint

Through the native Zoho Backstage API, this operation is `POST /v3/portals/:portal_id/events/:event_id/webhooks` (base URL `https://zohoapis.com/backstage`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-event-webhook.md) for the provider-specific parameters and requirements.

