# Meme API Universal API Examples

These examples use the MindCloud API key and Meme API connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Fetch Memes From Subreddit



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/memeAPI/actions/fetch-memes-from-subreddit/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "subreddit": "string",
    "count": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/memeAPI/actions/fetch-memes-from-subreddit/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "subreddit": "string",
      "count": 1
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
      "count": 1,
      "memes": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [Fetch Memes From Subreddit action reference](actions/fetch-memes-from-subreddit.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/memeAPI/latest/actions/fetch-memes-from-subreddit).
