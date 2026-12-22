# Agiliron Universal API Examples

These examples use the MindCloud API key and Agiliron connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Read Contact

Retrieves contact records from Agiliron.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agiliron/actions/read-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agiliron/actions/read-contact/run', {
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
  "data": [],
  "meta": {}
}
```

See the full [Read Contact action reference](actions/read-contact.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/agiliron/latest/actions/read-contact).

## Add Account

Creates a new account in Agiliron.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agiliron/actions/add-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agiliron/actions/add-account/run', {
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
  "data": [],
  "meta": {}
}
```

See the full [Add Account action reference](actions/add-account.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/agiliron/latest/actions/add-account).
