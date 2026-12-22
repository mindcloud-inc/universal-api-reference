# Florm: Get My Workspace

Retrieves your private workspace from Florm.

```
POST https://connect.mindcloud.co/v2/universal/apps/florm/actions/get-my-workspace/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Florm `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/florm/actions/get-my-workspace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/florm/actions/get-my-workspace/run', {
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
      "guid": "string",
      "name": "Ava Chen",
      "slug": "string",
      "teamGuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `guid` | string | GUID of the current Florm workspace. |
| `name` | string | Workspace name. |
| `slug` | string | Workspace slug. |
| `teamGuid` | string | GUID of the owning team. |

## Native endpoint

Through the native Florm API, this operation is `GET /v1/workspaces/my` (base URL `https://api.florm.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-my-workspace.md) for the provider-specific parameters and requirements.

