# Mx Toolbox Universal API Examples

These examples use the MindCloud API key and Mx Toolbox connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Check Blocklist



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mxToolbox/actions/check-blocklist/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "target": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mxToolbox/actions/check-blocklist/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "target": "string"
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
      "argumentType": "string",
      "command": "string",
      "commandArgument": "string",
      "errors": [
        {}
      ],
      "failed": [
        {}
      ],
      "hasSubscriptions": true,
      "information": [
        {}
      ],
      "isEndpoint": true,
      "isError": true,
      "passed": [
        {}
      ],
      "relatedLookups": [
        {}
      ],
      "reportingNameServer": "Ava Chen",
      "resourceRecordType": 1,
      "timeouts": [
        {}
      ],
      "timeRecorded": "2026-05-07T12:00:00.000Z",
      "timeToComplete": "string",
      "transcript": [
        {}
      ],
      "uid": "string",
      "warnings": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [Check Blocklist action reference](actions/check-blocklist.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/mxToolbox/latest/actions/check-blocklist).
