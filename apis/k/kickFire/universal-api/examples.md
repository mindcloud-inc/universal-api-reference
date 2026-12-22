# KickFire Universal API Examples

These examples use the MindCloud API key and KickFire connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Company by Website

Retrieves company firmographic data from KickFire by website.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kickFire/actions/get-company-by-website/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "website": "example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kickFire/actions/get-company-by-website/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "website": "example.com"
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
      "data": [
        [
          {}
        ]
      ],
      "results": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Company by Website action reference](actions/get-company-by-website.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/kickFire/latest/actions/get-company-by-website).
