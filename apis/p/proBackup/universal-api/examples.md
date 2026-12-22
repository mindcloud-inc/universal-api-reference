# ProBackup Universal API Examples

These examples use the MindCloud API key and ProBackup connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Platforms

Retrieves active backup platforms from ProBackup.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/proBackup/actions/list-platforms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/proBackup/actions/list-platforms/run', {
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
      "platforms": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [List Platforms action reference](actions/list-platforms.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/proBackup/latest/actions/list-platforms).
