# GitBook: List Change Requests

Retrieves change requests from a GitBook space.

```
POST https://connect.mindcloud.co/v2/universal/apps/gitBook/actions/list-change-requests/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GitBook `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gitBook/actions/list-change-requests/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "spaceId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gitBook/actions/list-change-requests/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "spaceId": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contributor` | string | no |  |
| `creator` | string | no |  |
| `orderBy` | string | no |  |
| `requestedReviewer` | string | no |  |
| `spaceId` | string | yes |  |
| `status` | string | no |  |
| `topic` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "comments": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "createdBy": {
        "displayName": "Ava Chen",
        "email": "ava@example.com",
        "id": "string"
      },
      "id": "string",
      "number": 1,
      "object": "string",
      "outdated": true,
      "revision": "string",
      "revisionInitial": "string",
      "space": "string",
      "status": "string",
      "subject": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "urls": {
        "app": "https://example.com",
        "location": "https://example.com"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `comments` | number |  |
| `createdAt` | date |  |
| `createdBy.displayName` | string |  |
| `createdBy.email` | string |  |
| `createdBy.id` | string |  |
| `id` | string |  |
| `number` | number |  |
| `object` | string |  |
| `outdated` | boolean |  |
| `revision` | string |  |
| `revisionInitial` | string |  |
| `space` | string |  |
| `status` | string |  |
| `subject` | string |  |
| `updatedAt` | date |  |
| `urls.app` | string |  |
| `urls.location` | string |  |

## Native endpoint

Through the native GitBook API, this operation is `GET /spaces/:spaceId/change-requests` (base URL `https://api.gitbook.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-change-requests.md) for the provider-specific parameters and requirements.

