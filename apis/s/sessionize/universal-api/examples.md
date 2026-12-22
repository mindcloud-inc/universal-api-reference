# Sessionize Universal API Examples

These examples use the MindCloud API key and Sessionize connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get All Event Data

Retrieves all event data from Sessionize.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sessionize/actions/get-all-event-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "endpointId": "jl4ktls0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sessionize/actions/get-all-event-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "endpointId": "jl4ktls0"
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
      "categories": [
        {}
      ],
      "questions": [
        {}
      ],
      "rooms": [
        {}
      ],
      "sessions": [
        {}
      ],
      "speakers": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [Get All Event Data action reference](actions/get-all-event-data.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/sessionize/latest/actions/get-all-event-data).
