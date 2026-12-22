# Nucleus One Universal API Examples

These examples use the MindCloud API key and Nucleus One connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get User Profile

Retrieves the current user profile from Nucleus One.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nucleusOne/actions/get-user-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nucleusOne/actions/get-user-profile/run', {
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
      "OTPSMSNumber": "string",
      "UserEmail": "ava@example.com",
      "UserName": "Ava Chen",
      "UserNameOverride": "Ava Chen",
      "UserPhone": "string",
      "UserProvider": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get User Profile action reference](actions/get-user-profile.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/nucleusOne/latest/actions/get-user-profile).
