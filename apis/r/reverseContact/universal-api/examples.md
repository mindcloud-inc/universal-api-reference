# Reverse Contact Universal API Examples

These examples use the MindCloud API key and Reverse Contact connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Usage



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reverseContact/actions/get-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reverseContact/actions/get-usage/run', {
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
      "creditsConsumed": 1,
      "key": {
        "dailyLimit": 1,
        "id": "string",
        "minuteRateLimit": {
          "left": 1,
          "limit": 1,
          "nextReset": "2026-05-07T12:00:00.000Z",
          "used": 1
        }
      },
      "workspace": {
        "allowDailyOvercost": true,
        "credits": {
          "left": 1,
          "total": 1,
          "used": 1
        },
        "dailyLimit": 1,
        "hasUnlimitedCredits": true,
        "id": "string",
        "minuteRateLimit": {
          "left": 1,
          "limit": 1,
          "nextReset": "2026-05-07T12:00:00.000Z",
          "used": 1
        }
      }
    }
  ],
  "meta": {}
}
```

See the full [Get Usage action reference](actions/get-usage.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/reverseContact/latest/actions/get-usage).
