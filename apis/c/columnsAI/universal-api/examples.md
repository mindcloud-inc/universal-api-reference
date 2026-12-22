# Columns AI Universal API Examples

These examples use the MindCloud API key and Columns AI connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Visual Template

Retrieves a visual template from Columns AI by visual ID.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/columnsAI/actions/get-visual-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "U6tALuJ3cTdPFw"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/columnsAI/actions/get-visual-template/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "U6tALuJ3cTdPFw"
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
      "access": {},
      "createdAt": {},
      "creator": "string",
      "current": "string",
      "graph": "string",
      "id": "string",
      "key": "string",
      "name": "Ava Chen",
      "shared": true,
      "thumb_base64": "string",
      "updatedAt": {},
      "version": 1,
      "versions": 1,
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Visual Template action reference](actions/get-visual-template.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/columnsAI/latest/actions/get-visual-template).

## Publish Graph

Publishes a graph to Columns AI.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/columnsAI/actions/publish-graph/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "g-example",
    "name": "Quarterly Sales",
    "graph": "[object Object]"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/columnsAI/actions/publish-graph/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "g-example",
      "name": "Quarterly Sales",
      "graph": "[object Object]"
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

See the full [Publish Graph action reference](actions/publish-graph.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/columnsAI/latest/actions/publish-graph).
