# Bitly Universal API Examples

These examples use the MindCloud API key and Bitly connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Expand Bitlink

Retrieves the long URL for a Bitly bitlink.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bitly/actions/expand-bitlink/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bitly/actions/expand-bitlink/run', {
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
      "createdAt": "string",
      "id": "string",
      "link": "https://example.com",
      "longUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Expand Bitlink action reference](actions/expand-bitlink.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/bitly/latest/actions/expand-bitlink).

## Bulk Update Group Bitlinks

Updates tags or archives multiple group bitlinks in Bitly.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bitly/actions/bulk-update-group-bitlinks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "action": "string",
    "groupGuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bitly/actions/bulk-update-group-bitlinks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "action": "string",
      "groupGuid": "string"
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
      "links": [
        "https://example.com"
      ]
    }
  ],
  "meta": {}
}
```

See the full [Bulk Update Group Bitlinks action reference](actions/bulk-update-group-bitlinks.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/bitly/latest/actions/bulk-update-group-bitlinks).
