# Address Auto-Complete by Fetchify Universal API Examples

These examples use the MindCloud API key and Address Auto-Complete by Fetchify connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Supported Countries

Retrieves supported address countries from Fetchify.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/addressAutoCompleteByFetchify/actions/list-supported-countries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/addressAutoCompleteByFetchify/actions/list-supported-countries/run', {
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
      "countries": [
        {
          "code": "string",
          "countryName": "Ava Chen",
          "intlLongName": "Ava Chen",
          "iso31661Alpha2": "string",
          "iso31661Alpha3": "string",
          "iso31661Numeric3": 1,
          "officialName": "Ava Chen",
          "shortCode": "string"
        }
      ],
      "ipLocation": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Supported Countries action reference](actions/list-supported-countries.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/addressAutoCompleteByFetchify/latest/actions/list-supported-countries).
