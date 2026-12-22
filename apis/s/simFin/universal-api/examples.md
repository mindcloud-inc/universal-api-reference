# SimFin Universal API Examples

These examples use the MindCloud API key and SimFin connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Download markets dataset

Retrieves the markets dataset from SimFin.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simFin/actions/download-markets-dataset/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/simFin/actions/download-markets-dataset/run', {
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
      "dataset": "string",
      "downloaded": true
    }
  ],
  "meta": {}
}
```

See the full [Download markets dataset action reference](actions/download-markets-dataset.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/simFin/latest/actions/download-markets-dataset).
