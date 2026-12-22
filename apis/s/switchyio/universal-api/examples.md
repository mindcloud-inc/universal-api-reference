# Switchy.io Universal API Examples

These examples use the MindCloud API key and Switchy.io connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Count Workspaces

Retrieves the workspace count from Switchy.io.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/switchyio/actions/count-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/switchyio/actions/count-workspaces/run', {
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
      "aggregate": {}
    }
  ],
  "meta": {}
}
```

See the full [Count Workspaces action reference](actions/count-workspaces.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/switchyio/latest/actions/count-workspaces).

## Bulk Update Links

Updates existing links in Switchy.io by domain and IDs.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/switchyio/actions/bulk-update-links/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "string",
    "idsCsv": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/switchyio/actions/bulk-update-links/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "string",
      "idsCsv": "string"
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
      "affected_rows": 1,
      "returning": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [Bulk Update Links action reference](actions/bulk-update-links.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/switchyio/latest/actions/bulk-update-links).
