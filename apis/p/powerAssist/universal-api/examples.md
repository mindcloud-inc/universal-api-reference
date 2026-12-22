# Power Assist Universal API Examples

These examples use the MindCloud API key and Power Assist connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Clean Whitespace

Cleans whitespace in a string with Power Assist.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/powerAssist/actions/clean-whitespace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "string": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/powerAssist/actions/clean-whitespace/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "string": "string"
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
      "Result": "string"
    }
  ],
  "meta": {}
}
```

See the full [Clean Whitespace action reference](actions/clean-whitespace.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/powerAssist/latest/actions/clean-whitespace).
