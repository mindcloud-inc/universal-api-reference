# Fireberry Universal API Examples

These examples use the MindCloud API key and Fireberry connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Contacts

Retrieves all contact records from Fireberry.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fireberry/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fireberry/actions/list-contacts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "accountid": "string",
      "accountname": "Ava Chen",
      "contactid": "string",
      "createdby": "string",
      "createdbyname": "Ava Chen",
      "createdon": "2026-05-07T12:00:00.000Z",
      "department": "string",
      "description": "string",
      "emailaddress1": "ava@example.com",
      "firstname": "Ava",
      "fullname": "Ava Chen",
      "isvalidforemail": "ava@example.com",
      "isvalidforemailcode": 1,
      "jobtitle": "string",
      "lastname": "Chen",
      "mobilephone1": "string",
      "modifiedby": "string",
      "modifiedbyname": "Ava Chen",
      "modifiedon": "2026-05-07T12:00:00.000Z",
      "ownerid": "string",
      "ownername": "Ava Chen",
      "salutation": "string",
      "salutationname": "Ava Chen",
      "telephone1": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Contacts action reference](actions/list-contacts.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/fireberry/latest/actions/list-contacts).
