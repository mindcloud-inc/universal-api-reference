# swiDOC Universal API Examples

These examples use the MindCloud API key and swiDOC connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Document Metadata

Retrieves document metadata from swiDOC by document ID.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/swiDOC/actions/get-document-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "documentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/swiDOC/actions/get-document-metadata/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
      "metadata": {
        "archivingEndDate": 1,
        "createdAt": 1,
        "description": "string",
        "fileName": "Ava Chen",
        "filePath": "string",
        "searchAttributes": [
          {}
        ],
        "tags": [
          "string"
        ]
      }
    }
  ],
  "meta": {}
}
```

See the full [Get Document Metadata action reference](actions/get-document-metadata.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/swiDOC/latest/actions/get-document-metadata).

## Archive Document

Archives a document in swiDOC.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/swiDOC/actions/archive-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileContent": "string",
    "metadata.fileName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/swiDOC/actions/archive-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileContent": "string",
      "metadata.fileName": "Ava Chen"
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
      "documentId": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Archive Document action reference](actions/archive-document.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/swiDOC/latest/actions/archive-document).
