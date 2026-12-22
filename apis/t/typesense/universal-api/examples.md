# Typesense Universal API Examples

These examples use the MindCloud API key and Typesense connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Health

Retrieves current cluster health from Typesense.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/typesense/actions/get-health/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/typesense/actions/get-health/run', {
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
      "ok": true,
      "response": {}
    }
  ],
  "meta": {}
}
```

See the full [Get Health action reference](actions/get-health.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/typesense/latest/actions/get-health).

## Clear Cache

Clears the current server cache in Typesense.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/typesense/actions/clear-cache/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/typesense/actions/clear-cache/run', {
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
      "response": {},
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Clear Cache action reference](actions/clear-cache.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/typesense/latest/actions/clear-cache).
