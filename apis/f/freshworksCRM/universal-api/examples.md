# Freshworks CRM Universal API Examples

These examples use the MindCloud API key and Freshworks CRM connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Contact Fields

Retrieves contact fields from Freshworks CRM.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freshworksCRM/actions/list-contact-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/freshworksCRM/actions/list-contact-fields/run', {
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
          "actionable": true,
          "base_model": "string",
          "choices": [
            {
              "id": "string",
              "position": 1,
              "value": "string"
            }
          ],
          "default": true,
          "id": 1,
          "label": "string",
          "name": "Ava Chen",
          "position": 1,
          "quick_add_position": 1,
          "required": true,
          "type": "string",
          "visible": true
        }
      ]
    }
  ],
  "meta": {}
}
```

See the full [List Contact Fields action reference](actions/list-contact-fields.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/freshworksCRM/latest/actions/list-contact-fields).

## Add Contacts To List

Adds contacts to a list in Freshworks CRM.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freshworksCRM/actions/add-contacts-to-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "ids[]": [
      1
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/freshworksCRM/actions/add-contacts-to-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "ids[]": [1]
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
      "message": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add Contacts To List action reference](actions/add-contacts-to-list.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/freshworksCRM/latest/actions/add-contacts-to-list).
