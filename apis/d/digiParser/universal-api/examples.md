# DigiParser Universal API Examples

These examples use the MindCloud API key and DigiParser connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Parsers



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/digiParser/actions/list-parsers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/digiParser/actions/list-parsers/run', {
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

See the full [List Parsers action reference](actions/list-parsers.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/digiParser/latest/actions/list-parsers).

## Reprocess Document



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/digiParser/actions/reprocess-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "parserId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/digiParser/actions/reprocess-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "parserId": "string"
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
      "status": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Reprocess Document action reference](actions/reprocess-document.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/digiParser/latest/actions/reprocess-document).
