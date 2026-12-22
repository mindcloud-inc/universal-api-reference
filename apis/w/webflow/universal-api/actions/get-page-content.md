# Webflow: Get Page Content

Retrieves static page content from Webflow.

```
POST https://connect.mindcloud.co/v2/universal/apps/webflow/actions/get-page-content/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Webflow `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webflow/actions/get-page-content/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pageId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webflow/actions/get-page-content/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pageId": "string"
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
| `pageId` | string | yes | Unique identifier for a Page. |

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
      "branchId": "string",
      "lastUpdated": "2026-05-07T12:00:00.000Z",
      "nodes": [
        {}
      ],
      "pageId": "string",
      "pagination": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `branchId` | string | Branch ID when content is versioned. |
| `lastUpdated` | date | Last content update timestamp. |
| `nodes` | array<object> | Page content nodes. |
| `pageId` | string | Page ID for the content response. |
| `pagination` | object | Pagination metadata for nodes. |

## Native endpoint

Through the native Webflow API, this operation is `GET /pages/:page_id/dom` (base URL `https://api.webflow.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-page-content.md) for the provider-specific parameters and requirements.

