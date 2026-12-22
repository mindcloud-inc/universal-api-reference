# HoorayHR Universal API Examples

These examples use the MindCloud API key and HoorayHR connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Users

Retrieves employee records from the HoorayHR directory.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hoorayHR/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hoorayHR/actions/list-users/run', {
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
      "civilStatus": "string",
      "companyId": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "currency": "string",
      "email": "ava@example.com",
      "entityId": 1,
      "firstName": "Ava",
      "gender": "string",
      "holidayPolicyId": 1,
      "id": 1,
      "isAdmin": 1,
      "isDemoData": true,
      "lastName": "Chen",
      "lastNameUsage": "Chen",
      "locale": "string",
      "nationality": "string",
      "status": 1,
      "timezone": "string",
      "travelAllowance": 1,
      "travelAllowanceCurrency": "string",
      "twoFactorAuthentication": 1,
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

See the full [List Users action reference](actions/list-users.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/hoorayHR/latest/actions/list-users).
