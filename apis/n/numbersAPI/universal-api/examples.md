# Numbers API Universal API Examples

These examples use the MindCloud API key and Numbers API connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Date Fact



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/numbersAPI/actions/get-date-fact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "month": 1,
    "day": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/numbersAPI/actions/get-date-fact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "month": 1,
      "day": 1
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
      "date": "string",
      "found": true,
      "number": 1,
      "text": "string",
      "type": "string",
      "year": 1
    }
  ],
  "meta": {}
}
```

See the full [Get Date Fact action reference](actions/get-date-fact.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/numbersAPI/latest/actions/get-date-fact).
