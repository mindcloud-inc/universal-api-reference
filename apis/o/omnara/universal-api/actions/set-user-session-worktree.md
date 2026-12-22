# Omnara: Set User Session Worktree



```
POST https://connect.mindcloud.co/v2/universal/apps/omnara/actions/set-user-session-worktree/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Omnara `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/omnara/actions/set-user-session-worktree/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/omnara/actions/set-user-session-worktree/run', {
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
      "checkpointMetadata": {},
      "checkpointRestorePending": true,
      "createdAt": "string",
      "currentCheckpointId": "string",
      "id": "string",
      "isMain": true,
      "lastHeartbeatAt": "string",
      "lastSyncedCheckpointId": "string",
      "managedMachineId": "string",
      "name": "Ava Chen",
      "path": "string",
      "updatedAt": "string",
      "userMachinePath": {
        "id": "string",
        "localPath": "string",
        "machineId": "string"
      },
      "workspaceId": "string",
      "worktreeType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `checkpointMetadata` | object |  |
| `checkpointRestorePending` | boolean |  |
| `createdAt` | string |  |
| `currentCheckpointId` | string |  |
| `id` | string |  |
| `isMain` | boolean |  |
| `lastHeartbeatAt` | string |  |
| `lastSyncedCheckpointId` | string |  |
| `managedMachineId` | string |  |
| `name` | string |  |
| `path` | string |  |
| `updatedAt` | string |  |
| `userMachinePath` | object |  |
| `userMachinePath.id` | string |  |
| `userMachinePath.localPath` | string |  |
| `userMachinePath.machineId` | string |  |
| `workspaceId` | string |  |
| `worktreeType` | string |  |

## Native endpoint

Through the native Omnara API, this operation is `PATCH /api/v1/worktrees/session/{sessionId}` (base URL `https://api.omnara.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/set-user-session-worktree.md) for the provider-specific parameters and requirements.

