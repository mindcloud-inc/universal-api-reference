# urlscan.io Universal API Examples

These examples use the MindCloud API key and urlscan.io connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Quotas

Retrieves your current API quotas from urlscan.io.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/urlscanio/actions/get-quotas/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/urlscanio/actions/get-quotas/run', {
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
      "limits": {},
      "scope": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Quotas action reference](actions/get-quotas.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/urlscanio/latest/actions/get-quotas).

## Close Incident

Updates an incident by closing it in urlscan.io.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/urlscanio/actions/close-incident/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/urlscanio/actions/close-incident/run', {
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
      "message": "string"
    }
  ],
  "meta": {}
}
```

See the full [Close Incident action reference](actions/close-incident.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/urlscanio/latest/actions/close-incident).
