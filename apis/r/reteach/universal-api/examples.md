# Reteach Universal API Examples

These examples use the MindCloud API key and Reteach connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Customer



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reteach/actions/get-customer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerIdentifier": "2bf64377-4a26-4439-9c69-323b9111ea70"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reteach/actions/get-customer/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerIdentifier": "2bf64377-4a26-4439-9c69-323b9111ea70"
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
      "authenticationMethod": "string",
      "birthDate": "string",
      "company": "string",
      "department": "string",
      "displayName": "Ava Chen",
      "email": "ava@example.com",
      "expiredNotificationMail": "string",
      "externalId": "string",
      "firstName": "Ava",
      "gender": "string",
      "id": "string",
      "language": "string",
      "lastLoginAt": "string",
      "lastName": "Chen",
      "location": "string",
      "manager": {},
      "managerId": "string",
      "note": "string",
      "position": "string",
      "registeredAt": "string",
      "setActiveAt": "string",
      "setInactiveAt": "string",
      "source": "string",
      "status": "string",
      "tags": [
        {}
      ],
      "team": "string",
      "timezone": "string",
      "userName": "Ava Chen",
      "userType": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Customer action reference](actions/get-customer.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/reteach/latest/actions/get-customer).
