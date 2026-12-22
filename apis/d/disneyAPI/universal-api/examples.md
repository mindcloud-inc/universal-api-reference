# Disney API Universal API Examples

These examples use the MindCloud API key and Disney API connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Character



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/disneyAPI/actions/get-character/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/disneyAPI/actions/get-character/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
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
      "data": {
        "_id": 1,
        "films": [
          "string"
        ],
        "imageUrl": "https://example.com",
        "name": "Ava Chen",
        "shortFilms": [
          "string"
        ],
        "sourceUrl": "https://example.com",
        "tvShows": [
          "string"
        ],
        "url": "https://example.com",
        "videoGames": [
          "string"
        ]
      },
      "info": {
        "count": 1,
        "nextPage": "string",
        "previousPage": "string",
        "totalPages": 1
      }
    }
  ],
  "meta": {}
}
```

See the full [Get Character action reference](actions/get-character.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/disneyAPI/latest/actions/get-character).
