# Feishu Document Universal API Examples

These examples use the MindCloud API key and Feishu Document connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Block

Retrieves a specific block from a Feishu document.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/feishuDocument/actions/get-block/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "blockId": "string",
    "documentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/feishuDocument/actions/get-block/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "blockId": "string",
      "documentId": "string"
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
      "code": 1,
      "data": {
        "block": {
          "block_id": "string",
          "block_type": 1,
          "parent_id": "string"
        }
      },
      "msg": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Block action reference](actions/get-block.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/feishuDocument/latest/actions/get-block).

## Create Document

Creates a new document in Feishu Docs.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/feishuDocument/actions/create-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/feishuDocument/actions/create-document/run', {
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
      "code": 1,
      "data": {
        "document": {
          "document_id": "string",
          "revision_id": 1,
          "title": "string"
        }
      },
      "msg": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create Document action reference](actions/create-document.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/feishuDocument/latest/actions/create-document).
