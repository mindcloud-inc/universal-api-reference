# Tiliter Universal API Examples

These examples use the MindCloud API key and Tiliter connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Health Check

Retrieves the Tiliter Recognition API health status.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tiliter/actions/health-check/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tiliter/actions/health-check/run', {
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
      "authenticatedCustomerId": {
        "dependency": {},
        "useCache": true
      },
      "it's": "string",
      "version": "string"
    }
  ],
  "meta": {}
}
```

See the full [Health Check action reference](actions/health-check.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/tiliter/latest/actions/health-check).

## Create Device

Creates a device in the Tiliter Recognition API.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tiliter/actions/create-device/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "deviceIdPath": "string",
    "deviceId": "string",
    "cameras[]": [
      "string"
    ],
    "operationalMode": "string",
    "storeId": "string",
    "departments[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tiliter/actions/create-device/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "deviceIdPath": "string",
      "deviceId": "string",
      "cameras[]": ["string"],
      "cameras[]": ["string"],
      "operationalMode": "string",
      "storeId": "string",
      "departments[]": ["string"],
      "departments[]": ["string"]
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
      "cameras": [
        "string"
      ],
      "departments": [
        "string"
      ],
      "deviceId": "string",
      "operationalMode": "string",
      "storeId": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create Device action reference](actions/create-device.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/tiliter/latest/actions/create-device).
