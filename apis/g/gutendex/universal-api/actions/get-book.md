# Gutendex: Get Book

Retrieves book details from Gutendex.

```
POST https://connect.mindcloud.co/v2/universal/apps/gutendex/actions/get-book/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gutendex `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gutendex/actions/get-book/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bookId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gutendex/actions/get-book/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bookId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bookId` | number | yes | Project Gutenberg book ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "authors": [
        {}
      ],
      "bookshelves": [
        "string"
      ],
      "copyright": true,
      "download_count": 1,
      "formats": {},
      "id": 1,
      "languages": [
        "string"
      ],
      "media_type": "string",
      "subjects": [
        "string"
      ],
      "summaries": [
        "string"
      ],
      "title": "string",
      "translators": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `authors` | array<object> |  |
| `bookshelves` | array<string> |  |
| `copyright` | boolean |  |
| `download_count` | number |  |
| `formats` | object |  |
| `id` | number |  |
| `languages` | array<string> |  |
| `media_type` | string |  |
| `subjects` | array<string> |  |
| `summaries` | array<string> |  |
| `title` | string |  |
| `translators` | array<object> |  |

## Native endpoint

Through the native Gutendex API, this operation is `GET /books/:bookId/` (base URL `https://gutendex.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-book.md) for the provider-specific parameters and requirements.

