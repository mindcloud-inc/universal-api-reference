# DataBridge Universal API Examples

These examples use the MindCloud API key and DataBridge connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Available Models

Retrieves available models from DataBridge.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataBridge/actions/get-available-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataBridge/actions/get-available-models/run', {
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
      "chatModels": [
        {}
      ],
      "defaultModels": {},
      "embeddingModels": [
        {}
      ],
      "providers": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

See the full [Get Available Models action reference](actions/get-available-models.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/dataBridge/latest/actions/get-available-models).

## Add Document To Folder

Adds a document to a folder in DataBridge.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataBridge/actions/add-document-to-folder/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataBridge/actions/add-document-to-folder/run', {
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
      "message": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add Document To Folder action reference](actions/add-document-to-folder.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/dataBridge/latest/actions/add-document-to-folder).
