# Confluence: List Pages In Space

Retrieves pages from a Confluence space.

```
POST https://connect.mindcloud.co/v2/universal/apps/confluenceCloud/actions/list-pages-in-space/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Confluence `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/confluenceCloud/actions/list-pages-in-space/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "cloudId": "string",
    "id": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/confluenceCloud/actions/list-pages-in-space/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "cloudId": "string",
      "id": "string"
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
| `cloudId` | string | yes | Confluence site cloud ID. Run List Accessible Resources to find it. |
| `id` | string | yes | ID of the Confluence space. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Links": {
        "base": "https://example.com"
      },
      "results": [
        {
          "authorId": "string",
          "createdAt": "string",
          "id": "string",
          "lastOwnerId": {},
          "Links": {
            "editui": "https://example.com",
            "edituiv2": "https://example.com",
            "tinyui": "https://example.com",
            "webui": "https://example.com"
          },
          "ownerId": "string",
          "parentId": {},
          "parentType": {},
          "position": 1,
          "spaceId": "string",
          "status": "string",
          "title": "string",
          "version": {
            "authorId": "string",
            "createdAt": "string",
            "message": "string",
            "minorEdit": true,
            "ncsStepVersion": {},
            "number": 1
          }
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Links.base` | string |  |
| `results[].authorId` | string |  |
| `results[].createdAt` | string |  |
| `results[].id` | string |  |
| `results[].lastOwnerId` | object |  |
| `results[].Links.editui` | string |  |
| `results[].Links.edituiv2` | string |  |
| `results[].Links.tinyui` | string |  |
| `results[].Links.webui` | string |  |
| `results[].ownerId` | string |  |
| `results[].parentId` | object |  |
| `results[].parentType` | object |  |
| `results[].position` | number |  |
| `results[].spaceId` | string |  |
| `results[].status` | string |  |
| `results[].title` | string |  |
| `results[].version.authorId` | string |  |
| `results[].version.createdAt` | string |  |
| `results[].version.message` | string |  |
| `results[].version.minorEdit` | boolean |  |
| `results[].version.ncsStepVersion` | object |  |
| `results[].version.number` | number |  |

## Native endpoint

Through the native Confluence API, this operation is `GET /ex/confluence/:cloudId/wiki/api/v2/spaces/:id/pages` (base URL `https://api.atlassian.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-pages-in-space.md) for the provider-specific parameters and requirements.

