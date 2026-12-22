# GSA Public Comment: List Dockets

Retrieves a list of dockets from GSA Public Comment.

```
POST https://connect.mindcloud.co/v2/universal/apps/gSAPublicComment/actions/list-dockets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GSA Public Comment `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gSAPublicComment/actions/list-dockets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gSAPublicComment/actions/list-dockets/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `agencyId` | string | no | Filter dockets by agency acronym, such as EPA. |
| `searchTerm` | string | no | Filter dockets by keyword or identifier. |
| `docketType` | string | no | Filter dockets by docket type. |
| `lastModifiedDate` | date | no | Filter dockets by last modified date in yyyy-MM-dd HH:mm:ss format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "attributes": {
            "agencyId": "string",
            "docketType": "string",
            "lastModifiedDate": "2026-05-07T12:00:00.000Z",
            "objectId": "string",
            "title": "string"
          },
          "id": "string",
          "links": {
            "self": "https://example.com"
          },
          "type": "string"
        }
      ],
      "meta": {
        "hasNextPage": true,
        "hasPreviousPage": true,
        "pageNumber": 1,
        "pageSize": 1,
        "totalElements": 1,
        "totalPages": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | Docket resources. |
| `data[].attributes.agencyId` | string |  |
| `data[].attributes.docketType` | string |  |
| `data[].attributes.lastModifiedDate` | date |  |
| `data[].attributes.objectId` | string |  |
| `data[].attributes.title` | string |  |
| `data[].id` | string | Docket ID. |
| `data[].links.self` | string |  |
| `data[].type` | string |  |
| `meta.hasNextPage` | boolean |  |
| `meta.hasPreviousPage` | boolean |  |
| `meta.pageNumber` | number |  |
| `meta.pageSize` | number |  |
| `meta.totalElements` | number |  |
| `meta.totalPages` | number |  |

## Native endpoint

Through the native GSA Public Comment API, this operation is `GET /dockets` (base URL `https://api.regulations.gov/v4`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-dockets.md) for the provider-specific parameters and requirements.

