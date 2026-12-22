# Zoho Backstage: List Event Members



```
POST https://connect.mindcloud.co/v2/universal/apps/zohoBackstage/actions/list-event-members/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Backstage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoBackstage/actions/list-event-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "portalId": "string",
    "eventId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoBackstage/actions/list-event-members/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "portalId": "string",
      "eventId": "string"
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "addedOn": "2026-05-07T12:00:00.000Z",
      "alternateTelephone": "string",
      "company": "string",
      "designation": "string",
      "email": "ava@example.com",
      "featured": true,
      "firstName": "Ava",
      "id": "string",
      "joinedOn": "2026-05-07T12:00:00.000Z",
      "lastName": "Chen",
      "role": "string",
      "status": 1,
      "statusString": "string",
      "telephone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addedOn` | date |  |
| `alternateTelephone` | string |  |
| `company` | string |  |
| `designation` | string |  |
| `email` | string |  |
| `featured` | boolean |  |
| `firstName` | string |  |
| `id` | string |  |
| `joinedOn` | date |  |
| `lastName` | string |  |
| `role` | string |  |
| `status` | number |  |
| `statusString` | string |  |
| `telephone` | string |  |

## Native endpoint

Through the native Zoho Backstage API, this operation is `GET /v3/portals/:portal_id/events/:event_id/members` (base URL `https://zohoapis.com/backstage`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-event-members.md) for the provider-specific parameters and requirements.

