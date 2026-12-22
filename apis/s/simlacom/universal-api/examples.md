# Simla.com Universal API Examples

These examples use the MindCloud API key and Simla.com connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Current API Credentials

Retrieves current API access details from Simla.com.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simlacom/actions/get-current-api-credentials/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/simlacom/actions/get-current-api-credentials/run', {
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

See the full [Get Current API Credentials action reference](actions/get-current-api-credentials.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/simlacom/latest/actions/get-current-api-credentials).
