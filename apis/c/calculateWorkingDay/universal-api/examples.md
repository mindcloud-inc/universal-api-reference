# Calculate Working Day Universal API Examples

These examples use the MindCloud API key and Calculate Working Day connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Basic Next Working Day

Retrieves the next Monday-to-Friday working day.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/calculateWorkingDay/actions/basic-next-working-day/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "date": "2026-04-29"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/calculateWorkingDay/actions/basic-next-working-day/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "date": "2026-04-29"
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
      "input_date": "string",
      "message_from_developer": "string",
      "more_info": "string",
      "next_working_day": "string"
    }
  ],
  "meta": {}
}
```

See the full [Basic Next Working Day action reference](actions/basic-next-working-day.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/calculateWorkingDay/latest/actions/basic-next-working-day).
