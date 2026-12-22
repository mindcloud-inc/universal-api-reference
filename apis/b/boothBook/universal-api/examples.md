# BoothBook Universal API Examples

These examples use the MindCloud API key and BoothBook connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Account

Retrieves account details from BoothBook.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/boothBook/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/boothBook/actions/get-account/run', {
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
      "affiliate": "string",
      "business_address": "string",
      "business_admin": "string",
      "business_country": "string",
      "business_name": "Ava Chen",
      "business_postcode": "string",
      "business_timezone": "string",
      "business_website": "string",
      "currency_code": "string",
      "currency_sign": "string",
      "is_paid": 1,
      "plan": "string",
      "result": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Account action reference](actions/get-account.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/boothBook/latest/actions/get-account).
