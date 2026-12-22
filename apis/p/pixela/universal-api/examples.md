# Pixela Universal API Examples

These examples use the MindCloud API key and Pixela connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Graphs

Retrieves all graph definitions in Pixela.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pixela/actions/list-graphs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "username": "a-know"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pixela/actions/list-graphs/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "username": "a-know"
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
      "color": "string",
      "description": "string",
      "id": "string",
      "isSecret": true,
      "name": "Ava Chen",
      "publishOptionalData": true,
      "purgeCacheURLs": [
        "https://example.com"
      ],
      "selfSufficient": "string",
      "startOnMonday": true,
      "timezone": "string",
      "type": "string",
      "unit": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Graphs action reference](actions/list-graphs.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/pixela/latest/actions/list-graphs).

## Add To Pixel

Adds quantity to today's Pixela pixel using the graph timezone.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pixela/actions/add-to-pixel/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "username": "Ava Chen",
    "graph_id": "string",
    "quantity": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pixela/actions/add-to-pixel/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "username": "Ava Chen",
      "graph_id": "string",
      "quantity": "string"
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
      "isSuccess": true,
      "message": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add To Pixel action reference](actions/add-to-pixel.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/pixela/latest/actions/add-to-pixel).
