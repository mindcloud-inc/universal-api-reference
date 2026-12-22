# Zoho Sprints: List Workspaces

Retrieves workspaces from Zoho Sprints.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoSprints/actions/list-workspaces/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Sprints `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoSprints/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoSprints/actions/list-workspaces/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "baseURL": "https://example.com",
      "createTeamAllowed": true,
      "defaultPortalId": "string",
      "myTeamId": "string",
      "ownerTeamIds": [
        "string"
      ],
      "portals": [
        {}
      ],
      "status": "string",
      "userDisplayName": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `baseURL` | string | Base Zoho Sprints URL returned by the workspace lookup. |
| `createTeamAllowed` | boolean | Whether the authenticated user can create new teams or workspaces. |
| `defaultPortalId` | string | Default portal identifier returned by Zoho Sprints for the authenticated user. |
| `myTeamId` | string | Primary team identifier for the authenticated user. |
| `ownerTeamIds` | array<string> | Workspace team identifiers associated with the authenticated user. |
| `portals` | array<object> | Workspace portal summaries visible to the authenticated user. |
| `status` | string | Zoho Sprints API status string for the workspace lookup. |
| `userDisplayName` | object | Map of user identifiers to display names returned by the workspace lookup. |

## Native endpoint

Through the native Zoho Sprints API, this operation is `GET /teams/` (base URL `https://sprintsapi.zoho.com/zsapi`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-workspaces.md) for the provider-specific parameters and requirements.

