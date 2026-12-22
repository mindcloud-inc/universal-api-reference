# OMDb: Search Titles

Finds titles in OMDb by search term.

```
POST https://connect.mindcloud.co/v2/universal/apps/oMDb/actions/search-titles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OMDb `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oMDb/actions/search-titles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "searchTitle": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oMDb/actions/search-titles/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "searchTitle": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `searchTitle` | string | yes | Title text to search across OMDb. |
| `type` | list | no | Restrict search results to a movie, series, or episode. One of: `episode`, `movie`, `series`. |
| `year` | number | no | Release year to narrow the search. |
| `page` | number | no | Results page number to return. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Response": "string",
      "Search": [
        {}
      ],
      "totalResults": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Response` | string |  |
| `Search` | array<object> |  |
| `totalResults` | string |  |

## Native endpoint

Through the native OMDb API, this operation is `GET /` (base URL `https://www.omdbapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-titles.md) for the provider-specific parameters and requirements.

