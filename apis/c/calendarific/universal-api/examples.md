# Calendarific Universal API Examples

These examples use the MindCloud API key and Calendarific connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Countries

Retrieves supported countries from Calendarific.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/calendarific/actions/list-countries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/calendarific/actions/list-countries/run', {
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
      "countryName": "Ava Chen",
      "flagUnicode": "string",
      "iso3166": "string",
      "supportedLanguages": 1,
      "totalHolidays": 1,
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Countries action reference](actions/list-countries.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/calendarific/latest/actions/list-countries).
