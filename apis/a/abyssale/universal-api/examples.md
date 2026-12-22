# Abyssale Universal API Examples

These examples use the MindCloud API key and Abyssale connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Fonts

Retrieves available fonts from Abyssale.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/abyssale/actions/get-fonts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/abyssale/actions/get-fonts/run', {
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
      "availableWeights": [
        1
      ],
      "id": "string",
      "name": "Ava Chen",
      "type": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Fonts action reference](actions/get-fonts.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/abyssale/latest/actions/get-fonts).

## Create Banner Export ZIP

Exports Abyssale banners as a ZIP archive.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/abyssale/actions/create-banner-export-zip/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ids[]": [
      "string"
    ],
    "callback_url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/abyssale/actions/create-banner-export-zip/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ids[]": ["string"],
      "callback_url": "https://example.com"
    }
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

See the full [Create Banner Export ZIP action reference](actions/create-banner-export-zip.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/abyssale/latest/actions/create-banner-export-zip).
