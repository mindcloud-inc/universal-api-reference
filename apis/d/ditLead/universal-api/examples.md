# DitLead Universal API Examples

These examples use the MindCloud API key and DitLead connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Validate API Key



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ditLead/actions/validate-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "keyType": "platform"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ditLead/actions/validate-api-key/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "keyType": "platform"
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
      "data": {
        "apiKeyData": {
          "_id": "string",
          "name": "Ava Chen"
        },
        "keyType": "string",
        "projectData": {
          "id": "string",
          "name": "Ava Chen",
          "slug": "string"
        }
      },
      "isValid": true,
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Validate API Key action reference](actions/validate-api-key.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/ditLead/latest/actions/validate-api-key).

## Add Contact To List



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ditLead/actions/add-contact-to-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contactId": "string",
    "listId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ditLead/actions/add-contact-to-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contactId": "string",
      "listId": "string"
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
      "data": {
        "message": "string"
      },
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Add Contact To List action reference](actions/add-contact-to-list.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/ditLead/latest/actions/add-contact-to-list).
