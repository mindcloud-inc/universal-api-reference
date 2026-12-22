# Joonto Universal API Examples

These examples use the MindCloud API key and Joonto connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List SMS Contacts



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/joonto/actions/list-sms-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/joonto/actions/list-sms-contacts/run', {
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
      "active": true,
      "billingCycle": "string",
      "companyName": "Ava Chen",
      "count": 1,
      "dateCreated": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "id": 1,
      "imageId": 1,
      "joontoPhone": "string",
      "joontoPhonePretty": "string",
      "locked": true,
      "name": "Ava Chen",
      "phone": "string",
      "phonePretty": "string",
      "phoneVerified": true,
      "plan": "string",
      "timeZone": "string",
      "timeZoneFriendly": "string",
      "timeZoneHours": 1,
      "timeZoneHoursAdd": 1,
      "userManagerStatus": "string"
    }
  ],
  "meta": {}
}
```

See the full [List SMS Contacts action reference](actions/list-sms-contacts.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/joonto/latest/actions/list-sms-contacts).
