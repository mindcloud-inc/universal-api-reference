# Autentique Universal API Examples

These examples use the MindCloud API key and Autentique connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Fetch Current User

Retrieves the current user from Autentique.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/autentique/actions/fetch-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/autentique/actions/fetch-current-user/run', {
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
      "email": "ava@example.com",
      "id": "string",
      "name": "Ava Chen",
      "organization": {
        "id": 1,
        "name": "Ava Chen",
        "uuid": "string"
      },
      "subscription": {
        "credits": 1,
        "documents": 1,
        "hasPremiumFeatures": true
      }
    }
  ],
  "meta": {}
}
```

See the full [Fetch Current User action reference](actions/fetch-current-user.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/autentique/latest/actions/fetch-current-user).
