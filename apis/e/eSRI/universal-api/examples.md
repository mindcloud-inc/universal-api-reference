# ESRI Universal API Examples

These examples use the MindCloud API key and ESRI connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Portal Self

Retrieves the current ArcGIS portal view.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eSRI/actions/portal-self/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eSRI/actions/portal-self/run', {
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
      "access": "string",
      "allSSL": true,
      "id": "string",
      "isPortal": true,
      "name": "Ava Chen",
      "urlKey": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Portal Self action reference](actions/portal-self.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/eSRI/latest/actions/portal-self).
