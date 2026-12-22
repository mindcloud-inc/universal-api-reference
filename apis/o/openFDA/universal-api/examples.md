# OpenFDA Universal API Examples

These examples use the MindCloud API key and OpenFDA connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Count Animal Veterinary Event Records

Counts animal veterinary event records in OpenFDA.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openFDA/actions/count-animal-veterinary-event-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openFDA/actions/count-animal-veterinary-event-records/run', {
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
      "meta": {},
      "results": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [Count Animal Veterinary Event Records action reference](actions/count-animal-veterinary-event-records.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/openFDA/latest/actions/count-animal-veterinary-event-records).
