# openpm Universal API Examples

These examples use the MindCloud API key and openpm connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Packages



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openpm/actions/list-packages/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openpm/actions/list-packages/run', {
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
      "contact_email": "ava@example.com",
      "created_at": "2026-05-07T12:00:00.000Z",
      "deleted_at": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "domain": "string",
      "id": "string",
      "legal_info_url": "https://example.com",
      "logo_url": "https://example.com",
      "machine_description": "string",
      "machine_name": "Ava Chen",
      "name": "Ava Chen",
      "published_at": "2026-05-07T12:00:00.000Z",
      "total_count": "string",
      "updated_at": "2026-05-07T12:00:00.000Z",
      "user_id": "string",
      "version": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Packages action reference](actions/list-packages.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/openpm/latest/actions/list-packages).

## Create Package



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openpm/actions/create-package/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "openapi": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openpm/actions/create-package/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "openapi": "string"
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
      "id": "string",
      "openapi": {},
      "version": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create Package action reference](actions/create-package.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/openpm/latest/actions/create-package).
