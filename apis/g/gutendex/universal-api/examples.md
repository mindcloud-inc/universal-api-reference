# Gutendex Universal API Examples

These examples use the MindCloud API key and Gutendex connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Book

Retrieves book details from Gutendex.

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

Example response:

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

See the full [Get Book action reference](actions/get-book.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/gutendex/latest/actions/get-book).
