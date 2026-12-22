# STAPI: Search Episodes



```
POST https://connect.mindcloud.co/v2/universal/apps/sTAPI/actions/search-episodes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a STAPI `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sTAPI/actions/search-episodes/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sTAPI/actions/search-episodes/run', {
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
| `title` | string | no | Episode title |

## Response

```json
{
  "success": true,
  "data": [
    {
      "episodes": [
        {
          "episodeNumber": 1,
          "seasonNumber": 1,
          "series": {
            "title": "string"
          },
          "title": "string",
          "uid": "string",
          "usAirDate": "string"
        }
      ],
      "page": {
        "firstPage": true,
        "lastPage": true,
        "numberOfElements": 1,
        "pageNumber": 1,
        "pageSize": 1,
        "totalElements": 1,
        "totalPages": 1
      },
      "sort": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `episodes` | array<object> |  |
| `episodes[].episodeNumber` | number |  |
| `episodes[].seasonNumber` | number |  |
| `episodes[].series` | object |  |
| `episodes[].series.title` | string |  |
| `episodes[].title` | string |  |
| `episodes[].uid` | string |  |
| `episodes[].usAirDate` | string |  |
| `page` | object |  |
| `page.firstPage` | boolean |  |
| `page.lastPage` | boolean |  |
| `page.numberOfElements` | number |  |
| `page.pageNumber` | number |  |
| `page.pageSize` | number |  |
| `page.totalElements` | number |  |
| `page.totalPages` | number |  |
| `sort` | object |  |

## Native endpoint

Through the native STAPI API, this operation is `POST /v1/rest/episode/search` (base URL `https://stapi.co/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-episodes.md) for the provider-specific parameters and requirements.

