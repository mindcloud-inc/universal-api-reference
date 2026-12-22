# PyPI Universal API Examples

These examples use the MindCloud API key and PyPI connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get File Provenance

Retrieves provenance for a PyPI distribution file.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pyPI/actions/get-file-provenance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "project": "sampleproject",
    "version": "4.0.0",
    "filename": "sampleproject-4.0.0.tar.gz"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pyPI/actions/get-file-provenance/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "project": "sampleproject",
      "version": "4.0.0",
      "filename": "sampleproject-4.0.0.tar.gz"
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
      "attestation_bundles": [
        {}
      ],
      "version": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get File Provenance action reference](actions/get-file-provenance.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/pyPI/latest/actions/get-file-provenance).
