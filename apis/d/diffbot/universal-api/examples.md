# Diffbot Universal API Examples

These examples use the MindCloud API key and Diffbot connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Account

Retrieves Diffbot account details and usage information.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/diffbot/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/diffbot/actions/get-account/run', {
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
      "created": "string",
      "email": "ava@example.com",
      "name": "Ava Chen",
      "plan": "string",
      "planCredits": 1,
      "planStart": "string",
      "status": "string",
      "token": "string",
      "usage": [
        {
          "credits": 1,
          "date": "string",
          "entities": 1,
          "extractions": 1,
          "facets": 1,
          "nlp": 1,
          "proxies": 1,
          "refresh": 1,
          "subtitles": 1,
          "videos": 1
        }
      ]
    }
  ],
  "meta": {}
}
```

See the full [Get Account action reference](actions/get-account.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/diffbot/latest/actions/get-account).
