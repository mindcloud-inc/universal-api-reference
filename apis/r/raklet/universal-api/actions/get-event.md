# Raklet: Get Event



```
POST https://connect.mindcloud.co/v2/universal/apps/raklet/actions/get-event/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Raklet `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/raklet/actions/get-event/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/raklet/actions/get-event/run', {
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
| `id` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "string",
      "city": "string",
      "country": "string",
      "currency": "string",
      "description": "string",
      "endDateTime": "2026-05-07T12:00:00.000Z",
      "eventImageUrl": "https://example.com",
      "eventTicketOptionCount": 1,
      "id": "string",
      "isPublic": true,
      "name": "Ava Chen",
      "organisationId": "string",
      "organisationName": "Ava Chen",
      "shortDescription": "string",
      "startDateTime": "2026-05-07T12:00:00.000Z",
      "timeZone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string |  |
| `city` | string |  |
| `country` | string |  |
| `currency` | string |  |
| `description` | string |  |
| `endDateTime` | date |  |
| `eventImageUrl` | string |  |
| `eventTicketOptionCount` | number |  |
| `id` | string |  |
| `isPublic` | boolean |  |
| `name` | string |  |
| `organisationId` | string |  |
| `organisationName` | string |  |
| `shortDescription` | string |  |
| `startDateTime` | date |  |
| `timeZone` | string |  |

## Native endpoint

Through the native Raklet API, this operation is `GET /app/organisations/:organisationId/events/:id` (base URL `https://api.raklet.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-event.md) for the provider-specific parameters and requirements.

