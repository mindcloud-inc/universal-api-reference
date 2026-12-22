# Beamer Universal API Examples

These examples use the MindCloud API key and Beamer connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Count Post Comments

Retrieves a post comment count from Beamer.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/beamer/actions/count-post-comments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "postId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/beamer/actions/count-post-comments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "postId": 1
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [],
  "meta": {}
}
```

See the full [Count Post Comments action reference](actions/count-post-comments.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/beamer/latest/actions/count-post-comments).

## Create Post

Creates a new post in Beamer.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/beamer/actions/create-post/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "title[]": [
      "string"
    ],
    "content[]": [
      "string"
    ],
    "category": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/beamer/actions/create-post/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "title[]": ["string"],
      "content[]": ["string"],
      "category": "string"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [],
  "meta": {}
}
```

See the full [Create Post action reference](actions/create-post.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/beamer/latest/actions/create-post).
