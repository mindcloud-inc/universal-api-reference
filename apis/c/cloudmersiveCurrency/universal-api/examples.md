# Cloudmersive Currency Universal API Examples

These examples use the MindCloud API key and Cloudmersive Currency connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Available Currencies

Retrieves available currencies from Cloudmersive Currency.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudmersiveCurrency/actions/list-available-currencies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudmersiveCurrency/actions/list-available-currencies/run', {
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
      "Currencies": [
        {
          "CountryISOTwoLetterCode": "string",
          "CountryName": "Ava Chen",
          "CountryThreeLetterCode": "string",
          "CurrencyEnglishName": "Ava Chen",
          "CurrencySymbol": "string",
          "IsEuropeanUnionMember": true,
          "ISOCurrencyCode": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

See the full [List Available Currencies action reference](actions/list-available-currencies.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/cloudmersiveCurrency/latest/actions/list-available-currencies).
