# DataCrush Universal API Examples

These examples use the MindCloud API key and DataCrush connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Search Contacts

Finds contacts in DataCrush by email address.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataCrush/actions/search-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "name@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataCrush/actions/search-contacts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "name@example.com"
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
      "result": "string",
      "rows": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [Search Contacts action reference](actions/search-contacts.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/dataCrush/latest/actions/search-contacts).

## Add Contact To Account

Adds a contact to an account in DataCrush.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataCrush/actions/add-contact-to-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "account_key": "string",
    "contact_key": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataCrush/actions/add-contact-to-account/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "account_key": "string",
      "contact_key": "string"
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
      "result": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add Contact To Account action reference](actions/add-contact-to-account.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/dataCrush/latest/actions/add-contact-to-account).
