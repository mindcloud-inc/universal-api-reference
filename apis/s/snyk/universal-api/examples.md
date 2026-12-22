# Snyk Universal API Examples

These examples use the MindCloud API key and Snyk connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Access Requests

Retrieves access requests for the current Snyk user.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/snyk/actions/get-access-requests/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/snyk/actions/get-access-requests/run', {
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
      "data": [
        {}
      ],
      "jsonapi": {},
      "links": {}
    }
  ],
  "meta": {}
}
```

See the full [List Access Requests action reference](actions/get-access-requests.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/snyk/latest/actions/get-access-requests).
