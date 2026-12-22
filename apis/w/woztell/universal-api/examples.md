# Woztell Universal API Examples

These examples use the MindCloud API key and Woztell connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get App Info

Retrieves app information from your Woztell workspace.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/woztell/actions/get-app-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/woztell/actions/get-app-info/run', {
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
  "data": [],
  "meta": {}
}
```

See the full [Get App Info action reference](actions/get-app-info.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/woztell/latest/actions/get-app-info).

## Create Audience

Creates an audience in your Woztell workspace.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/woztell/actions/create-audience/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/woztell/actions/create-audience/run', {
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
      "data": {
        "createAudience": {
          "audience": {
            "_id": "string",
            "channelId": "string",
            "createdAt": 1,
            "description": "string",
            "etag": "string",
            "id": "string",
            "name": "Ava Chen",
            "static": true,
            "updatedAt": 1
          },
          "clientMutationId": "string"
        }
      }
    }
  ],
  "meta": {}
}
```

See the full [Create Audience action reference](actions/create-audience.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/woztell/latest/actions/create-audience).
