# Horoscope Universal API Examples

These examples use the MindCloud API key and Horoscope connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Daily Horoscope



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/horoscope/actions/get-daily-horoscope/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sign": "aquarius"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/horoscope/actions/get-daily-horoscope/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sign": "aquarius"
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
      "data": {}
    }
  ],
  "meta": {}
}
```

See the full [Get Daily Horoscope action reference](actions/get-daily-horoscope.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/horoscope/latest/actions/get-daily-horoscope).
