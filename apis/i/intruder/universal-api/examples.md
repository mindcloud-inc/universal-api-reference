# Intruder Universal API Examples

These examples use the MindCloud API key and Intruder connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Check Health



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/intruder/actions/check-health/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/intruder/actions/check-health/run', {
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
      "authenticatedAs": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Check Health action reference](actions/check-health.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/intruder/latest/actions/check-health).

## Add Target



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/intruder/actions/add-target/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "address": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/intruder/actions/add-target/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "address": "string"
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
      "address": "string",
      "displayAddress": "string",
      "hasApiSchemas": true,
      "hasAuthentications": true,
      "id": 1,
      "licenseType": "string",
      "tags": [
        "string"
      ],
      "targetStatus": "string",
      "targetType": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add Target action reference](actions/add-target.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/intruder/latest/actions/add-target).
