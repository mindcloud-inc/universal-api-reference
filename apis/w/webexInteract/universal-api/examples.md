# Webex Interact Universal API Examples

These examples use the MindCloud API key and Webex Interact connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Retrieve account metadata

Retrieves account metadata from Webex Interact.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webexInteract/actions/retrieve-account-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webexInteract/actions/retrieve-account-metadata/run', {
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
      "account_balance": 1,
      "account_status": "string",
      "account_uid": "string",
      "created": "string",
      "default_currency": "string",
      "home_region": "string",
      "time_zone": "string"
    }
  ],
  "meta": {}
}
```

See the full [Retrieve account metadata action reference](actions/retrieve-account-metadata.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/webexInteract/latest/actions/retrieve-account-metadata).

## Create contact list

Creates a new contact list in Webex Interact.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webexInteract/actions/create-contact-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webexInteract/actions/create-contact-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen"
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
      "name": "Ava Chen",
      "uid": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create contact list action reference](actions/create-contact-list.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/webexInteract/latest/actions/create-contact-list).
