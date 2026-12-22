# JustSift Universal API Examples

These examples use the MindCloud API key and JustSift connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Person Fields



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/justSift/actions/list-person-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/justSift/actions/list-person-fields/run', {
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
      "displayName": "Ava Chen",
      "filterable": true,
      "id": "string",
      "objectKey": "string",
      "searchable": true,
      "type": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Person Fields action reference](actions/list-person-fields.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/justSift/latest/actions/list-person-fields).
