# OfficeMaps: Search Persons

Finds people in OfficeMaps by search filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/officeMaps/actions/search-persons/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OfficeMaps `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/officeMaps/actions/search-persons/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/officeMaps/actions/search-persons/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `searchTerm` | string | no | Filter persons by a general search term. |
| `sort` | string | no | Sort expression for the search results. |
| `pageSize` | number | no | Maximum number of persons per page. |
| `page` | number | no | Page number for the search results. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ],
      "page": 1,
      "pageSize": 1,
      "skip": 1,
      "sort": "string",
      "top": 1,
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | People returned by the search. |
| `page` | number | Current page when provided. |
| `pageSize` | number | Page size when provided. |
| `skip` | number | Skipped record count when provided. |
| `sort` | string | Applied sort expression. |
| `top` | number | Top record count when provided. |
| `total` | number | Total matching people. |

## Native endpoint

Through the native OfficeMaps API, this operation is `GET /v1/person` (base URL `https://api.officemaps.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-persons.md) for the provider-specific parameters and requirements.

