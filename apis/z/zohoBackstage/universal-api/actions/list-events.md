# Zoho Backstage: List Events



```
POST https://connect.mindcloud.co/v2/universal/apps/zohoBackstage/actions/list-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Backstage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoBackstage/actions/list-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "portalId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoBackstage/actions/list-events/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "portalId": "string"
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
| `status` | string | no | Filter events by lifecycle status. |
| `sortBy` | string | no | Sort events by a supported field. |
| `sortOrder` | string | no | Sort direction for the event list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "createdBy": {
        "email": "ava@example.com",
        "firstName": "Ava",
        "id": "string"
      },
      "createdTime": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "endTime": "2026-05-07T12:00:00.000Z",
      "eventType": 1,
      "eventTypeString": "string",
      "id": "string",
      "language": "string",
      "lastModifiedBy": {
        "email": "ava@example.com",
        "firstName": "Ava",
        "id": "string"
      },
      "lastModifiedTime": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "socialHandles": {
        "website": "string"
      },
      "space": {
        "id": "string"
      },
      "startTime": "2026-05-07T12:00:00.000Z",
      "status": 1,
      "statusString": "string",
      "summary": "string",
      "tags": [
        "string"
      ],
      "thumbnailUrl": "https://example.com",
      "timezone": "string",
      "websiteUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string |  |
| `createdBy.email` | string |  |
| `createdBy.firstName` | string |  |
| `createdBy.id` | string |  |
| `createdTime` | date |  |
| `description` | string |  |
| `endTime` | date |  |
| `eventType` | number |  |
| `eventTypeString` | string |  |
| `id` | string |  |
| `language` | string |  |
| `lastModifiedBy.email` | string |  |
| `lastModifiedBy.firstName` | string |  |
| `lastModifiedBy.id` | string |  |
| `lastModifiedTime` | date |  |
| `name` | string |  |
| `socialHandles.website` | string |  |
| `space.id` | string |  |
| `startTime` | date |  |
| `status` | number |  |
| `statusString` | string |  |
| `summary` | string |  |
| `tags` | array<string> |  |
| `thumbnailUrl` | string |  |
| `timezone` | string |  |
| `websiteUrl` | string |  |

## Native endpoint

Through the native Zoho Backstage API, this operation is `GET /v3/portals/:portal_id/events` (base URL `https://zohoapis.com/backstage`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-events.md) for the provider-specific parameters and requirements.

