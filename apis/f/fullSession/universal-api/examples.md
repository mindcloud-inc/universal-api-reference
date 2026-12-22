# FullSession Universal API Examples

These examples use the MindCloud API key and FullSession connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Website Sessions

Retrieves website visitor sessions from FullSession.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fullSession/actions/list-website-sessions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "string",
    "siteId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fullSession/actions/list-website-sessions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": "string",
      "siteId": "string"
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
      "activeTime": 1,
      "browser": "string",
      "browserFullVersion": "string",
      "city": "string",
      "country": "string",
      "countryCode": "string",
      "device": "string",
      "duration": 1,
      "endTime": 1,
      "exitPage": "string",
      "landingPage": "string",
      "os": "string",
      "pages": [
        {
          "fullPath": "string"
        }
      ],
      "referrer": "string",
      "startTime": 1,
      "userId": "string",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Website Sessions action reference](actions/list-website-sessions.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/fullSession/latest/actions/list-website-sessions).
