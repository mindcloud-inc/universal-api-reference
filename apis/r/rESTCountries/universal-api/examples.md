# REST Countries Universal API Examples

These examples use the MindCloud API key and REST Countries connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Country Names and Flags



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rESTCountries/actions/list-country-names-and-flags/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rESTCountries/actions/list-country-names-and-flags/run', {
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
      "cca2": "string",
      "cca3": "string",
      "flags": {
        "alt": "string",
        "png": "string",
        "svg": "string"
      },
      "name": {
        "common": "Ava Chen",
        "official": "Ava Chen"
      }
    }
  ],
  "meta": {}
}
```

See the full [List Country Names and Flags action reference](actions/list-country-names-and-flags.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/rESTCountries/latest/actions/list-country-names-and-flags).
