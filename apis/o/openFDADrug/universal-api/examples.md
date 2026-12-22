# openFDA Drug Universal API Examples

These examples use the MindCloud API key and openFDA Drug connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Count Drug Adverse Event Records

Counts drug adverse event records in openFDA Drug by field.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openFDADrug/actions/count-drug-adverse-event-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "count": "patient.drug.medicinalproduct.exact"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openFDADrug/actions/count-drug-adverse-event-records/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "count": "patient.drug.medicinalproduct.exact"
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
      "results": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [Count Drug Adverse Event Records action reference](actions/count-drug-adverse-event-records.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/openFDADrug/latest/actions/count-drug-adverse-event-records).
