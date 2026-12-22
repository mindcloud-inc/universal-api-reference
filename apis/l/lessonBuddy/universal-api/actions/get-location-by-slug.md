# LessonBuddy: Get Location By Slug

Retrieves a location from LessonBuddy by slug.

```
POST https://connect.mindcloud.co/v2/universal/apps/lessonBuddy/actions/get-location-by-slug/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LessonBuddy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lessonBuddy/actions/get-location-by-slug/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "slug": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lessonBuddy/actions/get-location-by-slug/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "slug": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `slug` | string | yes | LessonBuddy location slug. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addressId": 1,
      "closeDate": "2026-05-07T12:00:00.000Z",
      "displayName": "Ava Chen",
      "email": "ava@example.com",
      "hours": [
        {}
      ],
      "id": 1,
      "mapUrl": "https://example.com",
      "name": "Ava Chen",
      "openDate": "2026-05-07T12:00:00.000Z",
      "organizationId": 1,
      "phoneNumber": "string",
      "publishDate": "2026-05-07T12:00:00.000Z",
      "regionId": 1,
      "regionSlug": "string",
      "slug": "string",
      "timezone": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addressId` | number |  |
| `closeDate` | date |  |
| `displayName` | string |  |
| `email` | string |  |
| `hours` | array<object> |  |
| `id` | number |  |
| `mapUrl` | string |  |
| `name` | string |  |
| `openDate` | date |  |
| `organizationId` | number |  |
| `phoneNumber` | string |  |
| `publishDate` | date |  |
| `regionId` | number |  |
| `regionSlug` | string |  |
| `slug` | string |  |
| `timezone` | string |  |
| `type` | string |  |

## Native endpoint

Through the native LessonBuddy API, this operation is `GET /v2/location/locations/slug/:slug` (base URL `https://api.lessonbuddy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-location-by-slug.md) for the provider-specific parameters and requirements.

