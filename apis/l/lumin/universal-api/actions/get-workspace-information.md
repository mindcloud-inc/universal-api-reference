# Lumin: Get Workspace Information



```
POST https://connect.mindcloud.co/v2/universal/apps/lumin/actions/get-workspace-information/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lumin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lumin/actions/get-workspace-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lumin/actions/get-workspace-information/run', {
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
      "workspace": {
        "createdAt": 1,
        "id": "string",
        "name": "Ava Chen",
        "owner": "string",
        "totalMembers": 1,
        "totalSpaces": 1,
        "userRole": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `workspace.createdAt` | number |  |
| `workspace.id` | string |  |
| `workspace.name` | string |  |
| `workspace.owner` | string |  |
| `workspace.totalMembers` | number |  |
| `workspace.totalSpaces` | number |  |
| `workspace.userRole` | string |  |

## Native endpoint

Through the native Lumin API, this operation is `GET /workspaces/info` (base URL `https://api.luminpdf.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-workspace-information.md) for the provider-specific parameters and requirements.

