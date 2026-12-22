# Polaria Universal API Examples

These examples use the MindCloud API key and Polaria connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Brands

Retrieves brands from Polaria.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/polaria/actions/list-brands/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/polaria/actions/list-brands/run', {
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
      "apiKey": "string",
      "available": true,
      "color": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "displayedImage": "string",
      "displayedName": "Ava Chen",
      "id": "string",
      "name": "Ava Chen",
      "onlineGreetings": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "windowTitle": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Brands action reference](actions/list-brands.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/polaria/latest/actions/list-brands).

## Create Brand

Creates a new brand in Polaria.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/polaria/actions/create-brand/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/polaria/actions/create-brand/run', {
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
      "apiKey": "string",
      "available": true,
      "color": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "displayedImage": "string",
      "displayedName": "Ava Chen",
      "id": "string",
      "name": "Ava Chen",
      "onlineGreetings": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "windowTitle": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create Brand action reference](actions/create-brand.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/polaria/latest/actions/create-brand).
