# Plausible Analytics Universal API Examples

These examples use the MindCloud API key and Plausible Analytics connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Sites

Retrieves accessible sites from Plausible Analytics.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/plausibleAnalytics/actions/list-sites/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/plausibleAnalytics/actions/list-sites/run', {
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
      "domain": "string",
      "timezone": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Sites action reference](actions/list-sites.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/plausibleAnalytics/latest/actions/list-sites).

## Create Custom Property

Creates a custom property in a Plausible Analytics site.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/plausibleAnalytics/actions/create-custom-property/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/plausibleAnalytics/actions/create-custom-property/run', {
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
      "property": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create Custom Property action reference](actions/create-custom-property.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/plausibleAnalytics/latest/actions/create-custom-property).
