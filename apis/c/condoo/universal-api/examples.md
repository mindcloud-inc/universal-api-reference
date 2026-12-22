# condoo Universal API Examples

These examples use the MindCloud API key and condoo connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Retrieve User

Retrieves the current user from condoo.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/condoo/actions/retrieve-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/condoo/actions/retrieve-user/run', {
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
      "id": 1,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [Retrieve User action reference](actions/retrieve-user.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/condoo/latest/actions/retrieve-user).

## Create Custom Domain

Creates a new custom domain in condoo.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/condoo/actions/create-custom-domain/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "host": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/condoo/actions/create-custom-domain/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "host": "string"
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
      "id": 1
    }
  ],
  "meta": {}
}
```

See the full [Create Custom Domain action reference](actions/create-custom-domain.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/condoo/latest/actions/create-custom-domain).
