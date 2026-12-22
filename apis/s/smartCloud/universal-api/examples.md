# 2Smart Cloud Universal API Examples

These examples use the MindCloud API key and 2Smart Cloud connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get vendor info



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartCloud/actions/get-vendor-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartCloud/actions/get-vendor-profile/run', {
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
      "avatar_url": "https://example.com",
      "category": "string",
      "created": "string",
      "id": 1,
      "is_blocked": true,
      "login": "string",
      "mqttCredentials": {},
      "updated": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get vendor info action reference](actions/get-vendor-profile.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/smartCloud/latest/actions/get-vendor-profile).

## Bulk update favorite widgets groups positions



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartCloud/actions/bulk-update-favorite-widget-groups-bulk-update/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartCloud/actions/bulk-update-favorite-widget-groups-bulk-update/run', {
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
      "data": [
        {}
      ],
      "status": 1
    }
  ],
  "meta": {}
}
```

See the full [Bulk update favorite widgets groups positions action reference](actions/bulk-update-favorite-widget-groups-bulk-update.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/smartCloud/latest/actions/bulk-update-favorite-widget-groups-bulk-update).
