# ACLU Universal API Examples

These examples use the MindCloud API key and ACLU connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Node By NID

Retrieves a Torture Database node by numeric ID.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aCLU/actions/get-node-by-nid/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "nid": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aCLU/actions/get-node-by-nid/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "nid": 1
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
      "field_doc_date": [
        {}
      ],
      "field_doc_description": [
        {}
      ],
      "field_doc_draft": [
        {}
      ],
      "field_doc_foia": [
        {}
      ],
      "field_doc_handwritten_text": [
        {}
      ],
      "field_doc_id": [
        {}
      ],
      "field_doc_pdf": [
        {}
      ],
      "field_doc_release_date": [
        {}
      ],
      "field_doc_text": [
        {}
      ],
      "nid": 1,
      "path": "string",
      "title": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Node By NID action reference](actions/get-node-by-nid.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/aCLU/latest/actions/get-node-by-nid).
