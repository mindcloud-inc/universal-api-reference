# Docusnap365 Universal API Examples

These examples use the MindCloud API key and Docusnap365 connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Sites



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docusnap365/actions/list-sites/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docusnap365/actions/list-sites/run', {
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
      "buildings": [
        {}
      ],
      "desc": "string",
      "iconId": "string",
      "id": "string",
      "isOpen": true,
      "label": "string",
      "realm": "string",
      "resourceTypeId": "string",
      "search": true,
      "segment": "string",
      "show": true,
      "userDefined": true
    }
  ],
  "meta": {}
}
```

See the full [List Sites action reference](actions/list-sites.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/docusnap365/latest/actions/list-sites).
