# Outlign: Search Projects By Title

Finds projects in Outlign by title.

```
POST https://connect.mindcloud.co/v2/universal/apps/outlign/actions/search-projects-by-title/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Outlign `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/outlign/actions/search-projects-by-title/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "title": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/outlign/actions/search-projects-by-title/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "title": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `title` | string | yes | Filter projects by title using partial match |
| `perPage` | number | no | Number of results per page (max 1000) |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "client": {
            "id": 1,
            "title": "string"
          },
          "clientProjectType": "string",
          "company": {
            "id": 1,
            "title": "string"
          },
          "createdAt": "string",
          "description": "string",
          "id": 1,
          "internalProjectType": "string",
          "isClient": true,
          "isInternal": true,
          "members": [
            {
              "id": 1,
              "name": "Ava Chen"
            }
          ],
          "title": "string",
          "updatedAt": "string"
        }
      ],
      "links": {
        "first": "https://example.com",
        "last": {},
        "next": "https://example.com",
        "prev": {}
      },
      "meta": {
        "currentPage": 1,
        "currentPageUrl": "https://example.com",
        "from": 1,
        "path": "string",
        "perPage": 1,
        "to": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].client.id` | number |  |
| `data[].client.title` | string |  |
| `data[].clientProjectType` | string |  |
| `data[].company.id` | number |  |
| `data[].company.title` | string |  |
| `data[].createdAt` | string |  |
| `data[].description` | string |  |
| `data[].id` | number |  |
| `data[].internalProjectType` | string |  |
| `data[].isClient` | boolean |  |
| `data[].isInternal` | boolean |  |
| `data[].members[].id` | number |  |
| `data[].members[].name` | string |  |
| `data[].title` | string |  |
| `data[].updatedAt` | string |  |
| `links.first` | string |  |
| `links.last` | object |  |
| `links.next` | string |  |
| `links.prev` | object |  |
| `meta.currentPage` | number |  |
| `meta.currentPageUrl` | string |  |
| `meta.from` | number |  |
| `meta.path` | string |  |
| `meta.perPage` | number |  |
| `meta.to` | number |  |

## Native endpoint

Through the native Outlign API, this operation is `GET /projects` (base URL `https://go.outlign.co/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-projects-by-title.md) for the provider-specific parameters and requirements.

