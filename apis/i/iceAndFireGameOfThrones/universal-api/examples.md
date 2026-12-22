# Ice and Fire (Game of Thrones) Universal API Examples

These examples use the MindCloud API key and Ice and Fire (Game of Thrones) connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Book



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iceAndFireGameOfThrones/actions/get-book/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iceAndFireGameOfThrones/actions/get-book/run', {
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
        "string"
      ],
      "characters": [
        "string"
      ],
      "country": "string",
      "isbn": "string",
      "mediaType": "string",
      "name": "Ava Chen",
      "numberOfPages": 1,
      "povCharacters": [
        "string"
      ],
      "publisher": "string",
      "released": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Get Book action reference](actions/get-book.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/iceAndFireGameOfThrones/latest/actions/get-book).
