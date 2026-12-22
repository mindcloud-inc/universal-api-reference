# SMSGlobal Universal API Examples

These examples use the MindCloud API key and SMSGlobal connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get User Contact Details

Retrieves contact details for the authenticated SMSGlobal account.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSGlobal/actions/get-user-contact-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sMSGlobal/actions/get-user-contact-details/run', {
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
      "address": "string",
      "city": "string",
      "country": "string",
      "email": "ava@example.com",
      "id": 1,
      "name": "Ava Chen",
      "phone": "string",
      "postcode": "string",
      "state": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get User Contact Details action reference](actions/get-user-contact-details.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/sMSGlobal/latest/actions/get-user-contact-details).
