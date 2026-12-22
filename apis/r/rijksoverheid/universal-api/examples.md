# Rijksoverheid Universal API Examples

These examples use the MindCloud API key and Rijksoverheid connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get School Holidays By School Year

Retrieves school holidays for a school year from Rijksoverheid.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rijksoverheid/actions/get-school-holidays-by-school-year/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "schoolYear": "2029-2030"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rijksoverheid/actions/get-school-holidays-by-school-year/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "schoolYear": "2029-2030"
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
      "authorities": [
        "string"
      ],
      "canonical": "string",
      "content": [
        {}
      ],
      "creators": [
        "string"
      ],
      "id": "string",
      "language": "string",
      "lastmodified": "2026-05-07T12:00:00.000Z",
      "license": "string",
      "location": "string",
      "notice": "string",
      "rightsholders": [
        "string"
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get School Holidays By School Year action reference](actions/get-school-holidays-by-school-year.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/rijksoverheid/latest/actions/get-school-holidays-by-school-year).
