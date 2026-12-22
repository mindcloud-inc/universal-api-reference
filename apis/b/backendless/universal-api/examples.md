# Backendless Universal API Examples

These examples use the MindCloud API key and Backendless connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Root Directory

Retrieves the root directory listing from Backendless.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/backendless/actions/list-root-directory/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/backendless/actions/list-root-directory/run', {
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
      "createdOn": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "publicUrl": "https://example.com",
      "updatedOn": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [List Root Directory action reference](actions/list-root-directory.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/backendless/latest/actions/list-root-directory).

## Append File

Appends content to a file in Backendless.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/backendless/actions/append-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/backendless/actions/append-file/run', {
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
  "data": [],
  "meta": {}
}
```

See the full [Append File action reference](actions/append-file.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/backendless/latest/actions/append-file).
