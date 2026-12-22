# Webflow: List Pages

Retrieves a list of pages from Webflow.

```
POST https://connect.mindcloud.co/v2/universal/apps/webflow/actions/list-pages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Webflow `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webflow/actions/list-pages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "siteId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webflow/actions/list-pages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "siteId": "string"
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
| `siteId` | string | yes | Unique identifier for a Site. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `localeId` | string | no | Unique identifier for a specific Locale. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "branchId": "string",
      "canBranch": true,
      "collectionId": "string",
      "createdOn": "2026-05-07T12:00:00.000Z",
      "draft": true,
      "id": "string",
      "isBranch": true,
      "lastUpdated": "2026-05-07T12:00:00.000Z",
      "localeId": "string",
      "openGraph": {},
      "parentId": "string",
      "publishedPath": "string",
      "seo": {},
      "siteId": "string",
      "slug": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean |  |
| `branchId` | string |  |
| `canBranch` | boolean |  |
| `collectionId` | string |  |
| `createdOn` | date |  |
| `draft` | boolean |  |
| `id` | string |  |
| `isBranch` | boolean |  |
| `lastUpdated` | date |  |
| `localeId` | string |  |
| `openGraph` | object |  |
| `parentId` | string |  |
| `publishedPath` | string |  |
| `seo` | object |  |
| `siteId` | string |  |
| `slug` | string |  |
| `title` | string |  |

## Native endpoint

Through the native Webflow API, this operation is `GET /sites/:site_id/pages` (base URL `https://api.webflow.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-pages.md) for the provider-specific parameters and requirements.

