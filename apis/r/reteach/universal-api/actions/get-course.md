# Reteach: Get Course



```
POST https://connect.mindcloud.co/v2/universal/apps/reteach/actions/get-course/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reteach `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reteach/actions/get-course/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "courseId": "ee7eca39-ac77-424f-b3ad-53f8366fdfc6"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reteach/actions/get-course/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "courseId": "ee7eca39-ac77-424f-b3ad-53f8366fdfc6"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `courseId` | string | yes | The id of the course. Default: `ee7eca39-ac77-424f-b3ad-53f8366fdfc6`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "description": "string",
      "editUrl": "https://example.com",
      "endsAt": "string",
      "id": "string",
      "image": {},
      "isArchived": true,
      "isDraft": true,
      "isPublic": true,
      "isWaitlistEnabled": true,
      "name": "Ava Chen",
      "participationLimit": 1,
      "startsAt": "string",
      "status": "string",
      "type": "string",
      "updatedAt": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `description` | string |  |
| `editUrl` | string |  |
| `endsAt` | string |  |
| `id` | string |  |
| `image` | object |  |
| `isArchived` | boolean |  |
| `isDraft` | boolean |  |
| `isPublic` | boolean |  |
| `isWaitlistEnabled` | boolean |  |
| `name` | string |  |
| `participationLimit` | number |  |
| `startsAt` | string |  |
| `status` | string |  |
| `type` | string |  |
| `updatedAt` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Reteach API, this operation is `GET /course/{courseId}` (base URL `https://api.reteach.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-course.md) for the provider-specific parameters and requirements.

