# Feathery Universal API Examples

These examples use the MindCloud API key and Feathery connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Retrieve Account Information



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/feathery/actions/retrieve-account-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/feathery/actions/retrieve-account-information/run', {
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
      "accounts": [
        {}
      ],
      "team": "string"
    }
  ],
  "meta": {}
}
```

See the full [Retrieve Account Information action reference](actions/retrieve-account-information.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/feathery/latest/actions/retrieve-account-information).

## Copy a Form



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/feathery/actions/copy-a-form/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "form_name": "Ava Chen",
    "copy_form_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/feathery/actions/copy-a-form/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "form_name": "Ava Chen",
      "copy_form_id": "string"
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
      "active": true,
      "created_at": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "internal_id": "string",
      "name": "Ava Chen",
      "tags": [
        "string"
      ],
      "updated_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

See the full [Copy a Form action reference](actions/copy-a-form.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/feathery/latest/actions/copy-a-form).
