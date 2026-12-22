# Voog Universal API Examples

These examples use the MindCloud API key and Voog connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List My Sites

Retrieves all available sites from your Voog account.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voog/actions/list-my-sites/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/voog/actions/list-my-sites/run', {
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
  "data": [],
  "meta": {}
}
```

See the full [List My Sites action reference](actions/list-my-sites.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/voog/latest/actions/list-my-sites).

## Confirm Asset Upload

Confirms an asset upload in the current Voog site.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voog/actions/confirm-asset-upload/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "assetId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/voog/actions/confirm-asset-upload/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "assetId": 1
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

See the full [Confirm Asset Upload action reference](actions/confirm-asset-upload.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/voog/latest/actions/confirm-asset-upload).
