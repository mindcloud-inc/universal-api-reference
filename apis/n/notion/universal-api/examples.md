# Notion Universal API Examples

These examples use the MindCloud API key and Notion connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Retrieve Bot User

Retrieves the current bot user from Notion.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/notion/actions/retrieve-bot-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/notion/actions/retrieve-bot-user/run', {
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
      "avatarUrl": "https://example.com",
      "bot": {},
      "id": "string",
      "name": "Ava Chen",
      "object": "string",
      "person": {},
      "requestId": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

See the full [Retrieve Bot User action reference](actions/retrieve-bot-user.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/notion/latest/actions/retrieve-bot-user).

## Append Block Children

Appends child blocks to a Notion block.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/notion/actions/append-block-children/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "blockId": "string",
    "children": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/notion/actions/append-block-children/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "blockId": "string",
      "children": {}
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
      "block": {},
      "hasMore": true,
      "nextCursor": "string",
      "object": "string",
      "requestId": "string",
      "results": [
        {}
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

See the full [Append Block Children action reference](actions/append-block-children.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/notion/latest/actions/append-block-children).
