# Maildrip Universal API Examples

These examples use the MindCloud API key and Maildrip connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get user details



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/get-user-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/get-user-details/run', {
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
      "accessLevel": {},
      "emailSettings": {},
      "user": {}
    }
  ],
  "meta": {}
}
```

See the full [Get user details action reference](actions/get-user-details.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/maildrip/latest/actions/get-user-details).

## Add a contact



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/add-a-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/add-a-contact/run', {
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
      "data": {},
      "message": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add a contact action reference](actions/add-a-contact.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/maildrip/latest/actions/add-a-contact).
