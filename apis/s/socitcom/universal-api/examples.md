# Société.com Universal API Examples

These examples use the MindCloud API key and Société.com connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Client Information

Retrieves client account information from Société.com.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/socitcom/actions/get-client-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/socitcom/actions/get-client-information/run', {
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
      "compteactif": true,
      "creditmode": "string",
      "creditrestant": "string",
      "derniereversion": "string",
      "nbhit": 1,
      "versioncourante": "string",
      "versions": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [Get Client Information action reference](actions/get-client-information.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/socitcom/latest/actions/get-client-information).
