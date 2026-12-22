# Weights & Biases Universal API Examples

These examples use the MindCloud API key and Weights & Biases connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Server Info

Retrieves trace server information from Weights & Biases.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weightsBiases/actions/get-server-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weightsBiases/actions/get-server-info/run', {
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
      "min_required_weave_python_version": "string",
      "trace_server_version": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Server Info action reference](actions/get-server-info.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/weightsBiases/latest/actions/get-server-info).
