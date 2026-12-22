# AIHW MyHospitals Universal API Examples

These examples use the MindCloud API key and AIHW MyHospitals connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Dataset

Retrieves a dataset from AIHW MyHospitals.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aIHWMyHospitals/actions/get-dataset/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "datasetId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aIHWMyHospitals/actions/get-dataset/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "datasetId": 1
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
      "result": {},
      "version_information": {}
    }
  ],
  "meta": {}
}
```

See the full [Get Dataset action reference](actions/get-dataset.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/aIHWMyHospitals/latest/actions/get-dataset).
