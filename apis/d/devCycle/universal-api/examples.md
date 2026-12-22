# DevCycle Universal API Examples

These examples use the MindCloud API key and DevCycle connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Environments

Retrieves environments from DevCycle.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/devCycle/actions/list-environments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "project": "mindcloud"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/devCycle/actions/list-environments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "project": "mindcloud"
    },
    limit: 25,
    offset: 0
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
      "color": "string",
      "createdAt": "string",
      "createdBy": "string",
      "id": "string",
      "key": "string",
      "name": "Ava Chen",
      "projectId": "string",
      "readonly": true,
      "sdkKeys": {
        "client": [
          [
            {}
          ]
        ],
        "mobile": [
          [
            {}
          ]
        ],
        "server": [
          [
            {}
          ]
        ]
      },
      "type": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Environments action reference](actions/list-environments.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/devCycle/latest/actions/list-environments).
