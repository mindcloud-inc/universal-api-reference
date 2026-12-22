# ClinicalTrials.gov Universal API Examples

These examples use the MindCloud API key and ClinicalTrials.gov connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get API Version



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clinicalTrialsgov/actions/get-api-version/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clinicalTrialsgov/actions/get-api-version/run', {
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
      "apiVersion": "string",
      "dataTimestamp": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get API Version action reference](actions/get-api-version.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/clinicalTrialsgov/latest/actions/get-api-version).
