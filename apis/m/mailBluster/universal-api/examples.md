# MailBluster Universal API Examples

These examples use the MindCloud API key and MailBluster connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Fields

Retrieves all custom fields from MailBluster.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailBluster/actions/list-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailBluster/actions/list-fields/run', {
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
      "fields": [
        {
          "createdAt": "string",
          "fieldLabel": "string",
          "fieldMergeTag": "string",
          "id": 1,
          "updatedAt": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

See the full [List Fields action reference](actions/list-fields.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/mailBluster/latest/actions/list-fields).

## Create Lead

Creates a new lead in MailBluster.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailBluster/actions/create-lead/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "ava@example.com",
    "subscribed": true
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailBluster/actions/create-lead/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "ava@example.com",
      "subscribed": true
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
      "lead": {
        "createdAt": "string",
        "email": "ava@example.com",
        "fields": {},
        "firstName": "Ava",
        "fullName": "Ava Chen",
        "id": 1,
        "ipAddress": "string",
        "lastName": "Chen",
        "meta": {},
        "optInStatus": "string",
        "subscribed": true,
        "tags": [
          "string"
        ],
        "timezone": "string",
        "updatedAt": "string"
      },
      "message": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create Lead action reference](actions/create-lead.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/mailBluster/latest/actions/create-lead).
