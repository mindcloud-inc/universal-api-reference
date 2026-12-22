# Dynalist Universal API Examples

These examples use the MindCloud API key and Dynalist connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Documents And Folders

Retrieves documents and folders from Dynalist.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dynalist/actions/list-documents-and-folders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dynalist/actions/list-documents-and-folders/run', {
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
      "_code": "string",
      "_msg": "string",
      "files": [
        {}
      ],
      "root_file_id": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Documents And Folders action reference](actions/list-documents-and-folders.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/dynalist/latest/actions/list-documents-and-folders).

## Batch Edit Document Nodes

Updates multiple document nodes in Dynalist.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dynalist/actions/batch-edit-document-nodes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileId": "string",
    "changes[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dynalist/actions/batch-edit-document-nodes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileId": "string",
      "changes[]": [{}]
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
      "_code": "string",
      "_msg": "string",
      "new_node_ids": [
        "string"
      ],
      "results": [
        true
      ]
    }
  ],
  "meta": {}
}
```

See the full [Batch Edit Document Nodes action reference](actions/batch-edit-document-nodes.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/dynalist/latest/actions/batch-edit-document-nodes).
