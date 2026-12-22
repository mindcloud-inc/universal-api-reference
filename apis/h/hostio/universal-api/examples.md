# Host.io Universal API Examples

These examples use the MindCloud API key and Host.io connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Domain Full Details

Retrieves full domain details from Host.io.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hostio/actions/get-domain-full-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "google.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hostio/actions/get-domain-full-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "google.com"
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

See the full [Get Domain Full Details action reference](actions/get-domain-full-details.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/hostio/latest/actions/get-domain-full-details).
