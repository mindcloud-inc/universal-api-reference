# Hebcal Universal API Examples

These examples use the MindCloud API key and Hebcal connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Check Assur Melacha at Date Time

Checks whether work is forbidden at a date and time in Hebcal.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hebcal/actions/check-assur-melacha-at-date-time/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dt": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hebcal/actions/check-assur-melacha-at-date-time/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dt": "string"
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
      "date": "2026-05-07T12:00:00.000Z",
      "location": {
        "admin1": "string",
        "asciiname": "Ava Chen",
        "cc": "string",
        "city": "string",
        "country": "string",
        "geo": "string",
        "geonameid": 1,
        "latitude": 1,
        "longitude": 1,
        "title": "string",
        "tzid": "string"
      },
      "status": {
        "isAssurBemlacha": true,
        "localTime": "2026-05-07T12:00:00.000Z"
      },
      "version": "string"
    }
  ],
  "meta": {}
}
```

See the full [Check Assur Melacha at Date Time action reference](actions/check-assur-melacha-at-date-time.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/hebcal/latest/actions/check-assur-melacha-at-date-time).
