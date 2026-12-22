# City of Beverly Hills Universal API Examples

These examples use the MindCloud API key and City of Beverly Hills connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Layer

Retrieves feature layer details from City of Beverly Hills.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cityOfBeverlyHills/actions/get-feature-layer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "layerId": "string",
    "serviceName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cityOfBeverlyHills/actions/get-feature-layer/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "layerId": "string",
      "serviceName": "Ava Chen"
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
      "currentVersion": 1,
      "fields": [
        [
          {}
        ]
      ],
      "geometryType": "string",
      "id": 1,
      "name": "Ava Chen",
      "objectIdField": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Layer action reference](actions/get-feature-layer.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/cityOfBeverlyHills/latest/actions/get-feature-layer).
