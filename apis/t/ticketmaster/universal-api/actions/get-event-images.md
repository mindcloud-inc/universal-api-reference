# Ticketmaster: Get Event Images

Retrieves images for a specific event from Ticketmaster.

```
POST https://connect.mindcloud.co/v2/universal/apps/ticketmaster/actions/get-event-images/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ticketmaster `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ticketmaster/actions/get-event-images/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ticketmaster/actions/get-event-images/run', {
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
| `id` | string | yes | The unique identifier for the event. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "images": [
        {}
      ],
      "linkMoreInfo": "https://example.com",
      "nameOrigin": "Ava Chen",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `images` | array<object> |  |
| `linkMoreInfo` | string |  |
| `nameOrigin` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Ticketmaster API, this operation is `GET /discovery/v2/events/:id/images` (base URL `https://app.ticketmaster.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-event-images.md) for the provider-specific parameters and requirements.

