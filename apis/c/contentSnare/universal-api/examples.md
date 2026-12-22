# Content Snare Universal API Examples

These examples use the MindCloud API key and Content Snare connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Requests

Retrieves requests from Content Snare.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/contentSnare/actions/list-requests/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/contentSnare/actions/list-requests/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "value": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Requests action reference](actions/list-requests.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/contentSnare/latest/actions/list-requests).

## Approve All Submitted Fields

Approves all submitted fields for a request in Content Snare.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/contentSnare/actions/approve-all-submitted-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/contentSnare/actions/approve-all-submitted-fields/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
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

See the full [Approve All Submitted Fields action reference](actions/approve-all-submitted-fields.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/contentSnare/latest/actions/approve-all-submitted-fields).
