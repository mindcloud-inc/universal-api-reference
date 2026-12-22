# Satori Cyber Universal API Examples

These examples use the MindCloud API key and Satori Cyber connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Datastores

Retrieves datastore records from Satori Cyber.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/satoriCyber/actions/list-datastores/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": "acc_123456"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/satoriCyber/actions/list-datastores/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": "acc_123456"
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
      "count": 1,
      "records": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [List Datastores action reference](actions/list-datastores.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/satoriCyber/latest/actions/list-datastores).
