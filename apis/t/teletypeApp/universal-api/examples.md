# Teletype App Universal API Examples

These examples use the MindCloud API key and Teletype App connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Project Details

Retrieves project details from Teletype App.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teletypeApp/actions/get-project-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/teletypeApp/actions/get-project-details/run', {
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
      "createdAt": {},
      "domain": "string",
      "id": "string",
      "name": "Ava Chen",
      "ownerId": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Get Project Details action reference](actions/get-project-details.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/teletypeApp/latest/actions/get-project-details).

## Update Public API Settings

Updates public API settings in Teletype App.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teletypeApp/actions/update-public-api-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/teletypeApp/actions/update-public-api-settings/run', {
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
      "value": true
    }
  ],
  "meta": {}
}
```

See the full [Update Public API Settings action reference](actions/update-public-api-settings.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/teletypeApp/latest/actions/update-public-api-settings).
