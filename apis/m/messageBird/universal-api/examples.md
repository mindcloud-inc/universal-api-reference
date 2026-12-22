# MessageBird Universal API Examples

These examples use the MindCloud API key and MessageBird connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Workspace Channels



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/messageBird/actions/list-workspace-channels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/messageBird/actions/list-workspace-channels/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": "string"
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
      "nextPageToken": "string",
      "results": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [List Workspace Channels action reference](actions/list-workspace-channels.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/messageBird/latest/actions/list-workspace-channels).

## Add Allow/Block Rules in Bulk



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/messageBird/actions/add-allowblock-rules-in-bulk/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/messageBird/actions/add-allowblock-rules-in-bulk/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": "string"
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
      "bulkId": "string",
      "currentIndex": 1,
      "errors": [
        "string"
      ],
      "status": "string",
      "total": 1,
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add Allow/Block Rules in Bulk action reference](actions/add-allowblock-rules-in-bulk.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/messageBird/latest/actions/add-allowblock-rules-in-bulk).
