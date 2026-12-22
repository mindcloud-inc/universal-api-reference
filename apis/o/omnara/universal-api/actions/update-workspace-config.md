# Omnara: Update Workspace Config



```
POST https://connect.mindcloud.co/v2/universal/apps/omnara/actions/update-workspace-config/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Omnara `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/omnara/actions/update-workspace-config/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/omnara/actions/update-workspace-config/run', {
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
      "createdAt": "string",
      "gitHost": "string",
      "gitPath": "string",
      "id": "string",
      "updatedAt": "string",
      "userId": "string",
      "userMachinePaths": [
        {
          "localPath": "string",
          "userMachineId": "string"
        }
      ],
      "workspaceConfig": {
        "git": {
          "baseRef": "string",
          "remote": "string"
        },
        "remoteEnv": {
          "env": [
            {}
          ]
        },
        "setup": {
          "script": "string"
        },
        "sync": {
          "enabled": true
        }
      },
      "workspaceMetadata": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `gitHost` | string |  |
| `gitPath` | string |  |
| `id` | string |  |
| `updatedAt` | string |  |
| `userId` | string |  |
| `userMachinePaths` | array<object> |  |
| `userMachinePaths[]` | object |  |
| `userMachinePaths[].localPath` | string |  |
| `userMachinePaths[].userMachineId` | string |  |
| `workspaceConfig` | object |  |
| `workspaceConfig.git` | object |  |
| `workspaceConfig.git.baseRef` | string |  |
| `workspaceConfig.git.remote` | string |  |
| `workspaceConfig.remoteEnv` | object |  |
| `workspaceConfig.remoteEnv.env` | array<object> |  |
| `workspaceConfig.remoteEnv.env[]` | object |  |
| `workspaceConfig.setup` | object |  |
| `workspaceConfig.setup.script` | string |  |
| `workspaceConfig.sync` | object |  |
| `workspaceConfig.sync.enabled` | boolean |  |
| `workspaceMetadata` | object |  |

## Native endpoint

Through the native Omnara API, this operation is `PATCH /api/v1/workspaces/{workspaceId}/config` (base URL `https://api.omnara.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-workspace-config.md) for the provider-specific parameters and requirements.

