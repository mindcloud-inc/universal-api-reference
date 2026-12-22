# Mediastack: Search News Sources

Finds news sources in Mediastack.

```
POST https://connect.mindcloud.co/v2/universal/apps/mediastack/actions/search-news-sources/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mediastack `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mediastack/actions/search-news-sources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "search": "abc"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mediastack/actions/search-news-sources/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "search": "abc"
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
| `search` | string | yes | Required search keyword for matching news sources. Example: `abc`. |
| `countries` | string | no | One or more comma-separated 2-letter country codes. Prefix a country with - to exclude it. Example: `us,gb,-de`. |
| `languages` | string | no | One or more comma-separated 2-letter language codes. Prefix a language with - to exclude it. Example: `en,-de`. |
| `categories` | string | no | One or more comma-separated categories. Prefix a category with - to exclude it. Example: `general,technology`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "code": "string",
      "country": "string",
      "language": "string",
      "name": "Ava Chen",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string | News category for the source. |
| `code` | string | Mediastack source code returned by the runtime response. |
| `country` | string | Two-letter source country code. |
| `language` | string | Two-letter source language code. |
| `name` | string | Display name of the news source. |
| `url` | string | Source website URL. |

## Native endpoint

Through the native Mediastack API, this operation is `GET /sources` (base URL `https://api.mediastack.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-news-sources.md) for the provider-specific parameters and requirements.

