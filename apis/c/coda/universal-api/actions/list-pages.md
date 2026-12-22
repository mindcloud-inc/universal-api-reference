# Coda: List Pages

Retrieves pages from a Coda doc.

```
POST https://connect.mindcloud.co/v2/universal/apps/coda/actions/list-pages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Coda `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coda/actions/list-pages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "docId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coda/actions/list-pages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "docId": "string"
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
| `docId` | list | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "authors": {
        "context": "string",
        "email": "ava@example.com",
        "name": "Ava Chen",
        "type": "string"
      },
      "browserLink": "https://example.com",
      "contentType": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "createdBy": {
        "context": "string",
        "email": "ava@example.com",
        "name": "Ava Chen",
        "type": "string"
      },
      "href": "string",
      "id": "string",
      "isEffectivelyHidden": true,
      "isHidden": true,
      "name": "Ava Chen",
      "subtitle": "string",
      "type": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "updatedBy": {
        "context": "string",
        "email": "ava@example.com",
        "name": "Ava Chen",
        "type": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `authors.context` | string |  |
| `authors.email` | string |  |
| `authors.name` | string |  |
| `authors.type` | string |  |
| `browserLink` | string |  |
| `contentType` | string |  |
| `createdAt` | date |  |
| `createdBy.context` | string |  |
| `createdBy.email` | string |  |
| `createdBy.name` | string |  |
| `createdBy.type` | string |  |
| `href` | string |  |
| `id` | string |  |
| `isEffectivelyHidden` | boolean |  |
| `isHidden` | boolean |  |
| `name` | string |  |
| `subtitle` | string |  |
| `type` | string |  |
| `updatedAt` | date |  |
| `updatedBy.context` | string |  |
| `updatedBy.email` | string |  |
| `updatedBy.name` | string |  |
| `updatedBy.type` | string |  |

## Native endpoint

Through the native Coda API, this operation is `GET /docs/:docId/pages` (base URL `https://coda.io/apis/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-pages.md) for the provider-specific parameters and requirements.

