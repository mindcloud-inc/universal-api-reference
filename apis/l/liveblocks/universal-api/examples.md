# Liveblocks Universal API Examples

These examples use the MindCloud API key and Liveblocks connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Rooms

Retrieves rooms from Liveblocks.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/liveblocks/actions/get-rooms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/liveblocks/actions/get-rooms/run', {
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

Example response:

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ],
      "nextCursor": "string",
      "nextPage": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Rooms action reference](actions/get-rooms.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/liveblocks/latest/actions/get-rooms).

## Add Comment Reaction

Creates a comment reaction in Liveblocks.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/liveblocks/actions/add-comment-reaction/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/liveblocks/actions/add-comment-reaction/run', {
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

Example response:

```json
{
  "success": true,
  "data": [
    {
      "attachments": [
        {}
      ],
      "body": {},
      "createdAt": "string",
      "deletedAt": "string",
      "editedAt": "string",
      "id": "string",
      "metadata": {},
      "reactions": [
        {}
      ],
      "roomId": "string",
      "threadId": "string",
      "type": "string",
      "userId": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add Comment Reaction action reference](actions/add-comment-reaction.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/liveblocks/latest/actions/add-comment-reaction).
