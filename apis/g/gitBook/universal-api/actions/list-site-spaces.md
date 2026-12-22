# GitBook: List Site Spaces

Retrieves spaces attached to a GitBook site.

```
POST https://connect.mindcloud.co/v2/universal/apps/gitBook/actions/list-site-spaces/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GitBook `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gitBook/actions/list-site-spaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": "string",
    "siteId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gitBook/actions/list-site-spaces/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationId": "string",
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
| `default` | boolean | no |  |
| `organizationId` | string | yes |  |
| `shareKey` | string | no |  |
| `siteId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "default": true,
      "draft": true,
      "hasAdvancedCustomizationFeature": true,
      "hidden": true,
      "id": "string",
      "object": "string",
      "path": "string",
      "space": {
        "createdAt": "2026-05-07T12:00:00.000Z",
        "defaultLevel": "string",
        "editMode": "string",
        "emoji": "string",
        "id": "string",
        "organization": "string",
        "revision": "string",
        "title": "string",
        "updatedAt": "2026-05-07T12:00:00.000Z",
        "urls": {
          "app": "https://example.com",
          "location": "https://example.com"
        },
        "visibility": "string"
      },
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `default` | boolean |  |
| `draft` | boolean |  |
| `hasAdvancedCustomizationFeature` | boolean |  |
| `hidden` | boolean |  |
| `id` | string |  |
| `object` | string |  |
| `path` | string |  |
| `space.createdAt` | date |  |
| `space.defaultLevel` | string |  |
| `space.editMode` | string |  |
| `space.emoji` | string |  |
| `space.id` | string |  |
| `space.organization` | string |  |
| `space.revision` | string |  |
| `space.title` | string |  |
| `space.updatedAt` | date |  |
| `space.urls.app` | string |  |
| `space.urls.location` | string |  |
| `space.visibility` | string |  |
| `title` | string |  |

## Native endpoint

Through the native GitBook API, this operation is `GET /orgs/:organizationId/sites/:siteId/site-spaces` (base URL `https://api.gitbook.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-site-spaces.md) for the provider-specific parameters and requirements.

