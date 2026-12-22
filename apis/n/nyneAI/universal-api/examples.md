# Nyne AI Universal API Examples

These examples use the MindCloud API key and Nyne AI connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get API Usage

Retrieves API usage details from Nyne AI.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nyneAI/actions/get-api-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nyneAI/actions/get-api-usage/run', {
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
      "breakdown": {},
      "credits_by_api": {},
      "limits": {},
      "month": 1,
      "period": "string",
      "success": true,
      "timestamp": "2026-05-07T12:00:00.000Z",
      "year": 1
    }
  ],
  "meta": {}
}
```

See the full [Get API Usage action reference](actions/get-api-usage.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/nyneAI/latest/actions/get-api-usage).
