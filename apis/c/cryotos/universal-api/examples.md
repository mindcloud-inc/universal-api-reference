# Cryotos Universal API Examples

These examples use the MindCloud API key and Cryotos connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Current User



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cryotos/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cryotos/actions/get-current-user/run', {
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
      "activated": true,
      "authorities": [
        "string"
      ],
      "communicationEmail": "ava@example.com",
      "companyId": 1,
      "countryCode": "string",
      "dateFormat": "string",
      "dateTimeFormat": "string",
      "designation": "string",
      "email": "ava@example.com",
      "firstName": "Ava",
      "fullName": "Ava Chen",
      "id": 1,
      "langKey": "string",
      "lastName": "Chen",
      "mobilePhone": "string",
      "passwordExpired": true,
      "roleName": "Ava Chen",
      "tenantId": "string",
      "userGroupIds": [
        1
      ],
      "userGroupNames": [
        "Ava Chen"
      ],
      "workflowType": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Current User action reference](actions/get-current-user.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/cryotos/latest/actions/get-current-user).
