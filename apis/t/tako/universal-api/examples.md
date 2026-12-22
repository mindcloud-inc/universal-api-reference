# Tako Universal API Examples

These examples use the MindCloud API key and Tako connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Tool Descriptions

Retrieves tool descriptions from Tako.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tako/actions/list-tool-descriptions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tako/actions/list-tool-descriptions/run', {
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
      "search_tools": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [List Tool Descriptions action reference](actions/list-tool-descriptions.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/tako/latest/actions/list-tool-descriptions).

## Connect File

Connects a file to Tako for analysis.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tako/actions/connect-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileUrl": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tako/actions/connect-file/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileUrl": "https://example.com"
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
      "id": "string",
      "message": "string",
      "metadata": {}
    }
  ],
  "meta": {}
}
```

See the full [Connect File action reference](actions/connect-file.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/tako/latest/actions/connect-file).
