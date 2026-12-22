# Printify Universal API Examples

These examples use the MindCloud API key and Printify connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Shops

Retrieves shops from Printify.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/printify/actions/list-shops/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/printify/actions/list-shops/run', {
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
      "id": 1,
      "salesChannel": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Shops action reference](actions/list-shops.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/printify/latest/actions/list-shops).

## Archive Upload

Archives an uploaded image in Printify.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/printify/actions/archive-upload/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "image_id": "69d963664abf53269b1252a5"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/printify/actions/archive-upload/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "image_id": "69d963664abf53269b1252a5"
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
      "id": "string"
    }
  ],
  "meta": {}
}
```

See the full [Archive Upload action reference](actions/archive-upload.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/printify/latest/actions/archive-upload).
